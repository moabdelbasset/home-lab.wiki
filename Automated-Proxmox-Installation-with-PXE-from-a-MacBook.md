This guide documents how I reinstalled my homelab with Proxmox VE on ZFS, using a MacBook as a temporary PXE server. The MacBook was connected over **Wi-Fi**, while the homelab server used **Ethernet**.

The process combines the Proxmox automated installer, an answer file, iPXE, dnsmasq, and a small HTTP server. After selecting the installation entry in the boot menu, the installation runs unattended and powers off when finished.

> **Destructive step:** the installer erases the disk selected in the answer file. Verify backups and match the installation disk by its exact serial number before proceeding.

## Tested environment

| Component | Tested configuration |
|---|---|
| Provisioning laptop | MacBook Pro, Apple M3 Pro, macOS Tahoe 26.0.1 |
| Mac connection | Wi-Fi |
| Homelab connection | Wired Ethernet, Intel I226-V |
| Homelab hardware | AMD Ryzen 7 6800H, approximately 32 GB RAM |
| Firmware | AMI UEFI |
| Proxmox installer ISO | Proxmox VE 9.2-1, x86-64 |
| Preparation tool | `proxmox-auto-install-assistant` 9.2.8 |
| Mac PXE service | dnsmasq 2.93 |
| Installation disk | Lexar NM790 2 TB NVMe |
| Target filesystem | Single-disk ZFS |
| Backup storage | Separate external drive containing an existing ZFS pool |

The ISO installed Proxmox packages at version 9.2.2. An ISO's release label and the installed package version are different things; apply suitable updates after installation.

### Values used in this guide

The network addresses below match the tested topology. The hostname, MAC address, disk serial, email, and credentials are examples or placeholders.

| Setting | Example |
|---|---|
| Home network | `192.168.178.0/24` |
| Router / gateway | `192.168.178.1` |
| MacBook IP | `192.168.178.11` |
| MacBook Wi-Fi interface | `en0` |
| Proxmox management IP | `192.168.178.41` |
| New hostname | `pve.example.net` |
| Server Ethernet MAC — replace | `02:00:00:00:00:41` |
| Installation disk serial — replace | `REPLACE_WITH_TARGET_DISK_SERIAL` |
| Existing external backup pool | `sata` |

Reserve the Mac's IP in the router and ensure the Proxmox management address will not be assigned to another device. `en0` is not universally Wi-Fi; verify your own interface.

## How it works

```mermaid
flowchart LR
    R[Home router: DHCP addresses] --> S[Homelab: UEFI network boot]
    M[MacBook: dnsmasq proxy DHCP] --> S
    S --> T[MacBook: TFTP bootloader]
    T --> I[iPXE on the homelab]
    I --> H[MacBook: HTTP installer files]
    H --> A[Proxmox automated installer]
    A --> Z[Selected NVMe: ZFS rpool]
```

The router remains the DHCP address allocator. dnsmasq runs in **proxy-DHCP mode** and provides boot information to the intended server. TFTP supplies the small UEFI bootloader; HTTP supplies the kernel, initrd, and prepared installation ISO. [dnsmasq reference](https://thekelleys.org.uk/dnsmasq/docs/dnsmasq-man.html)

The Mac only serves files. Its Apple Silicon architecture does not need to match the x86-64 server. The Linux preparation tool runs on an existing Proxmox host or a suitably configured Linux build machine.

### Does Wi-Fi work?

It worked in this setup. The Mac and server must be on the same reachable LAN, and the router/access point must allow the required traffic between Wi-Fi and Ethernet. Guest Wi-Fi, client isolation, VLAN boundaries, or broadcast filtering can interfere.

A successful SSH connection does not prove PXE discovery works. Test HTTP, TFTP, and an actual firmware network boot before serving the destructive installer. Use wired Ethernet for the Mac if Wi-Fi discovery is unreliable.

## 1. Inventory the existing server

**Run on the current Proxmox host:**

```bash
hostname -f
pveversion
findmnt -no SOURCE,FSTYPE /
lsblk -o NAME,SIZE,MODEL,SERIAL,FSTYPE,MOUNTPOINTS
zpool status -P
zfs list
pvesm status
cat /etc/network/interfaces
ip -br link
ip -4 route
qm list
pct list
```

Record the boot disk, target disk, backup disk, management NIC MAC address, gateway, and guest storage locations.

My original OS used ext4 on LVM on a smaller Samsung NVMe. The Lexar 2 TB held the `tank` ZFS pool. Reinstalling onto the Lexar meant erasing **all of `tank`**, including any backups stored inside it.

A copy of `/tank/all` is not a copy of every dataset or virtual disk in `tank`. VM zvols and container datasets can live outside that directory.

## 2. Back up and verify before reinstalling

Create fresh backups of every VM and container you intend to keep. Store them on a drive that will not be erased.

**Example on the old Proxmox host, with the external pool mounted at `/sata`:**

```bash
mountpoint -q /sata || exit 1
export BACKUP_DIR=/sata/pre-reinstall
mkdir -p "$BACKUP_DIR/dump" "$BACKUP_DIR/host"
chmod 700 "$BACKUP_DIR"

# Standard umask lets unprivileged-container backup workers read temporary files.
# The parent backup directory remains accessible only to root.
(
  umask 022
  vzdump --all 1 --mode snapshot --compress zstd \
    --dumpdir "$BACKUP_DIR/dump" --remove 0
)
```

Snapshot mode allows running VMs to stay online, but application consistency still depends on the guest and its workloads. Stop guests cleanly for the final backup if you require a consistent shutdown state. Any writes after a backup are not included in it.

Save host configuration and cloud-init snippets separately:

```bash
(
  umask 077
  tar -czf "$BACKUP_DIR/host/host-config.tar.gz" /etc
  if [ -d /var/lib/vz/snippets ]; then
    tar -czf "$BACKUP_DIR/host/snippets.tar.gz" /var/lib/vz/snippets
  fi
)
```

These archives contain sensitive host configuration. Keep them private. They are recovery references; do not overwrite a fresh installation's entire `/etc` or `/etc/pve` with them.

Check backup logs, then verify the new compressed VM archives:

```bash
bash <<'VERIFY'
set -euo pipefail
shopt -s nullglob
archives=("$BACKUP_DIR"/dump/*.vma.zst)
((${#archives[@]} > 0)) || { echo 'No VM archives found'; exit 1; }
for archive in "${archives[@]}"; do
  echo "Verifying $archive"
  zstd -q -d -c "$archive" | vma verify -
done
for archive in "$BACKUP_DIR"/dump/*.tar.zst; do
  echo "Checking container archive $archive"
  zstd -q -d -c "$archive" | tar -tf - >/dev/null
done
VERIFY
```

Also perform a restore test using an unused guest ID and storage with enough free space. Keep the restored guest stopped and disable its autostart before testing anything else. Archive checks and a successful restore do not, by themselves, prove every application works.

In my preparation, all 15 VM archives and both container archives passed verification. One VM was successfully restored to a separate, stopped test guest.

## 3. Prepare the installer on Linux

Use the existing host while it is still available, or a separate Linux machine with the appropriate Proxmox package repository configured.

**Run as root on the Linux build host:**

```bash
apt update
apt install proxmox-auto-install-assistant xorriso

proxmox-auto-install-assistant --version
proxmox-auto-install-assistant prepare-iso --help

umask 077
mkdir -p /root/proxmox-pxe/pxe
cd /root/proxmox-pxe
```

Confirm the tool supports `--pxe` and `--pxe-loader`. These options generate the network-boot assets and iPXE configuration. [Proxmox preparation tool](https://github.com/proxmox/pve-installer/blob/master/proxmox-auto-install-assistant/src/main.rs)

If `apt update` fails with an enterprise repository authentication error, correct the repository configuration for your subscription status first. Do not disable signature checking to work around it.

Download the **x86-64** ISO appropriate for the target server from the [official Proxmox download page](https://www.proxmox.com/en/downloads/proxmox-virtual-environment/iso) and compare its SHA-256 checksum with the published value.

For the specific ISO tested here:

```bash
curl -fL --retry 3 \
  https://enterprise.proxmox.com/iso/proxmox-ve_9.2-1.iso \
  -o proxmox-ve_9.2-1.iso

printf '%s  %s\n' \
  '4e88fe416df9b527624a175f24c9aa07c714d3332afb1ee3dbf3879573ef2c6c' \
  'proxmox-ve_9.2-1.iso' | sha256sum -c -
```

Use the matching published checksum if selecting another release. Stop if verification fails.

## 4. Create the answer file

**Inspect identifiers on the physical target before shutting it down:**

```bash
lsblk -d -o NAME,SIZE,MODEL,SERIAL
udevadm info --query=property --name=/dev/nvme1n1
proxmox-auto-install-assistant device-info -t network
```

The device name above is only an inspection example. The answer file will use a serial filter so it does not depend on NVMe enumeration order.

Create `/root/proxmox-pxe/answer.toml` on the build host:

```toml
[global]
keyboard = "en-us"
country = "nl"
fqdn = "pve.example.net"
mailto = "admin@example.net"
timezone = "Europe/Amsterdam"
root-password-hashed = "REPLACE_WITH_A_VALID_PASSWORD_HASH"
root-ssh-keys = ["ssh-ed25519 REPLACE_WITH_YOUR_PUBLIC_KEY"]
reboot-mode = "power-off"

[network]
source = "from-answer"
cidr = "192.168.178.41/24"
gateway = "192.168.178.1"
dns = "192.168.178.1"
filter.ID_NET_NAME_MAC = "enx020000000041"

[disk-setup]
filesystem = "zfs"
zfs.raid = "raid0"
zfs.ashift = 12
zfs.compress = "lz4"
zfs.checksum = "on"
filter.ID_SERIAL_SHORT = "REPLACE_WITH_TARGET_DISK_SERIAL"
```

Replace all placeholders. Copy the NIC's actual `ID_NET_NAME_MAC` value from the device information; the example corresponds to the example MAC in this guide. Confirm your router provides DNS before using it as the resolver. Setting the hostname does not create a DNS record—configure local name resolution separately.

Generate a new password hash interactively on Linux, for example:

```bash
openssl passwd -6
```

Do not put a plaintext password on the command line. Paste the resulting hash into the private answer file, and use your SSH **public** key, never your private key. In my installation I preserved the previous root password using its existing hash; generating a new password is also possible.

```bash
chmod 600 /root/proxmox-pxe/answer.toml
proxmox-auto-install-assistant validate-answer /root/proxmox-pxe/answer.toml
```

**Run device matching on the physical target, not an unrelated build machine:**

```bash
proxmox-auto-install-assistant device-match disk \
  'ID_SERIAL_SHORT=REPLACE_WITH_TARGET_DISK_SERIAL'

proxmox-auto-install-assistant device-match network \
  'ID_NET_NAME_MAC=enx020000000041'
```

Each filter must select exactly the intended device. Schema validation does not prove that the right disk will be selected.

With one selected disk, `zfs.raid = "raid0"` produces a single-disk ZFS pool. It has **no disk redundancy**. The resulting layout is:

```text
Lexar 2 TB
└── rpool
    ├── ROOT/pve-1    Proxmox root filesystem
    ├── data          VM/container storage: local-zfs
    └── var-lib-vz    File storage: local
```

## 5. Generate the PXE files

**On the Linux build host:**

```bash
cd /root/proxmox-pxe
proxmox-auto-install-assistant prepare-iso proxmox-ve_9.2-1.iso \
  --fetch-from iso \
  --answer-file answer.toml \
  --pxe-loader ipxe \
  --output pxe
```

The tested version generated:

```text
pxe/
├── boot.ipxe
├── initrd.img
├── proxmox-ve_9.2-1-auto-from-iso.iso
└── vmlinuz
```

Keep the generated kernel and initrd boot directives together. Serving an ordinary ISO alone is not the same as preparing the Proxmox PXE installation assets.

For an isolated installation test, also build a normal bootable ISO:

```bash
proxmox-auto-install-assistant prepare-iso proxmox-ve_9.2-1.iso \
  --fetch-from iso \
  --answer-file answer.toml \
  --output proxmox-homelab-auto.iso
```

I tested this ISO in a UEFI VM with disposable disk files: one virtual NVMe carried the target serial, and another represented the disk to preserve. The guest used isolated networking. The installer completed, the second disk's checksum stayed unchanged, and the new system booted with ZFS root. Never attach the physical disks to this test.

> **Keep generated media private.** The prepared ISO contains the answer file, including the root password hash. Do not commit it, the real answer file, or host backups to GitHub. HTTP serving exposes the files to reachable LAN clients; limit serving to the trusted installation window and stop it afterward. A PXE MAC filter does not restrict HTTP downloads.

## 6. Set up the MacBook

**Run on the Mac:**

```bash
brew install dnsmasq python
networksetup -listallhardwareports
ipconfig getifaddr en0

mkdir -p "$HOME/proxmox-pxe/tftp" "$HOME/proxmox-pxe/http"
chmod 700 "$HOME/proxmox-pxe"
```

Copy the generated files while the build host is still available. Replace the build-host address if different:

```bash
scp -r root@192.168.178.41:/root/proxmox-pxe/pxe/. \
  "$HOME/proxmox-pxe/http/"
```

Download the x86-64 UEFI iPXE loader:

```bash
curl -fL https://boot.ipxe.org/x86_64-efi/snponly.efi \
  -o "$HOME/proxmox-pxe/tftp/snponly.efi"
```

Use the loader for the **target server's architecture**, not the Mac's. The architecture-specific path is listed in the [official iPXE download directory](https://boot.ipxe.org/).

### Configure dnsmasq

Create `$HOME/proxmox-pxe/dnsmasq.conf` with this content. Replace the MAC, interface, IP, and absolute TFTP path with your values:

```ini
# The home router remains the DNS/DHCP address server.
port=0
interface=en0
bind-interfaces

dhcp-range=192.168.178.0,proxy,255.255.255.0

# Answer PXE requests only for the intended server NIC.
dhcp-host=02:00:00:00:00:41,set:homelab
dhcp-ignore=tag:!homelab

# Chain from firmware PXE to iPXE, then to the HTTP script.
dhcp-userclass=set:ipxe,iPXE
pxe-service=tag:!ipxe,7,"Homelab iPXE",snponly.efi,192.168.178.11
pxe-service=tag:!ipxe,9,"Homelab iPXE",snponly.efi,192.168.178.11
dhcp-boot=tag:ipxe,http://192.168.178.11:8080/boot.ipxe

enable-tftp
tftp-root=/Users/YOUR_MAC_USERNAME/proxmox-pxe/tftp
log-dhcp
```

The two architecture values accommodate x86-64 UEFI firmware that reports either value. The MAC must be the physical port connected to the switch.

Validate without starting services:

```bash
"$(brew --prefix dnsmasq)/sbin/dnsmasq" \
  --test --conf-file="$HOME/proxmox-pxe/dnsmasq.conf"
```

## 7. Prove PXE works without loading an installer

Use a **separate directory** for the harmless test. Do not serve the real installer files yet.

**On the Mac:**

```bash
mkdir -p "$HOME/proxmox-pxe/test-http"
cat > "$HOME/proxmox-pxe/test-http/boot.ipxe" <<'IPXE'
#!ipxe
echo PXE NETWORK TEST PASSED
echo No installer has been loaded and no disks have been changed.
prompt Press a key to return to firmware
exit
IPXE
```

Open three Mac Terminal tabs and keep them open.

**Tab 1 — test HTTP server:**

```bash
python3 -m http.server 8080 --bind 192.168.178.11 \
  --directory "$HOME/proxmox-pxe/test-http"
```

**Tab 2 — PXE/TFTP service:**

```bash
sudo "$(brew --prefix dnsmasq)/sbin/dnsmasq" \
  --no-daemon --conf-file="$HOME/proxmox-pxe/dnsmasq.conf"
```

Enter the Mac login password at the `sudo` prompt. No characters appear while typing it.

**Tab 3 — prevent idle sleep:**

```bash
caffeinate -i
```

Keep the Mac connected to power with its lid open. Allow the relevant incoming connections if macOS prompts. HTTP uses TCP 8080; PXE discovery and TFTP also need their UDP traffic allowed.

While the homelab's existing OS is still running, check HTTP from it:

```bash
curl --noproxy '*' -f http://192.168.178.11:8080/boot.ipxe
```

Next, shut down running guests cleanly and restart the server. Enable UEFI Network Stack and IPv4 PXE Support in firmware if necessary, then select the connected Ethernet port's UEFI IPv4 network boot entry.

On my AMI firmware, the entry was named **UEFI: PXE IPv4 Intel(R) Ethernet Controller I226-V**. A board with two NICs may show two similar entries.

If iPXE starts but does not load the script, enter its shell with Ctrl+B and run:

```ipxe
dhcp
chain http://192.168.178.11:8080/boot.ipxe
```

Success is the message **PXE NETWORK TEST PASSED**. This confirms more than an HTTP download: firmware discovery, TFTP, iPXE, and HTTP worked across the Wi-Fi/wired path.

Standard unsigned iPXE may require Secure Boot to be disabled for this boot path. This guide does not configure a signed Secure Boot chain.

## 8. Switch to the unattended installation menu

Stop the test HTTP and dnsmasq processes with Ctrl+C. Keep the Mac awake.

Replace `$HOME/proxmox-pxe/http/boot.ipxe` with the following. Adjust the IP, hostname label, and generated ISO filename as needed:

```ipxe
#!ipxe
set base http://192.168.178.11:8080

menu Homelab Proxmox installer
item exit Exit without installing
item install ERASE target NVMe and install pve.example.net
choose --default exit --timeout 30000 target || goto exit
goto ${target}

:install
kernel ${base}/vmlinuz ramdisk_size=16777216 rw quiet initrd=initrd.img splash=silent proxmox-start-auto-installer
initrd ${base}/initrd.img
initrd ${base}/proxmox-ve_9.2-1-auto-from-iso.iso proxmox.iso
boot

:exit
exit
```

The default entry exits. Selecting **Install** is the deliberate destructive action; installation is then unattended.

Restart HTTP with the real payload directory:

```bash
python3 -m http.server 8080 --bind 192.168.178.11 \
  --directory "$HOME/proxmox-pxe/http"
```

Restart dnsmasq in its other Terminal tab using the same command as before.

Before selecting Install:

- Verify that the required backups have passed checks and are on the external drive.
- Power off the server cleanly, then disconnect the external backup drive.
- Confirm the exact disk and NIC filters were validated before shutdown.
- Confirm all installation files are on the Mac, so the old Proxmox host is no longer needed to serve them.

Boot the server through PXE and select the installation entry. Leave the Mac's services running until the installation finishes.

## 9. Boot from the new installation disk

The answer file sets `reboot-mode = "power-off"`. A successful installation therefore **powers the server off**. Power-off alone is not proof of success; verify the installed system afterward.

Stop the Mac's HTTP, dnsmasq, and caffeinate processes with Ctrl+C. Turn the server on and select the new NVMe installation.

This was the most important firmware detail in my installation: **the old Samsung disk still had a bootable Proxmox installation**. Choosing a generic entry called `proxmox` booted that old system.

On my AMI firmware:

1. Enter Setup by tapping **Del** immediately after restart.
2. Open **Boot → UEFI NVME Drive BBS Priorities**.
3. Move **UEFI OS (Lexar SSD NM790 2TB)** to the first NVMe position.
4. Return to the main Boot page and place the NVMe category ahead of Network/PXE.
5. Save and exit. My firmware used **F4**; other boards may use a different key.

**UEFI NETWORK Drive BBS Priorities** is a different submenu: it orders Ethernet adapters, not disks.

## 10. Verify the installed system

**On the server console or through SSH:**

```bash
hostname -f
findmnt -no SOURCE,FSTYPE /
zpool status -P
pvesm status
ip -4 -br address
systemctl is-active pveproxy pvedaemon
pveversion
```

Expected results for this example:

| Check | Expected result |
|---|---|
| Hostname | `pve.example.net` |
| Root filesystem | `rpool/ROOT/pve-1`, type `zfs` |
| Main pool | `rpool`, ONLINE |
| Guest storage | `local-zfs`, active, backed by `rpool/data` |
| Management IP | `192.168.178.41/24` on `vmbr0` |
| Proxmox services | Both active |
| Web UI | `https://192.168.178.41:8006/` |

Use username `root` and the password corresponding to the hash supplied in the answer file. In the web UI, select Linux PAM authentication.

A reinstall normally generates a new SSH host key. Verify its fingerprint from the server console before replacing the old trusted entry on the Mac:

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Do not treat any arbitrary host-key change as safe just because a reinstall was planned.

After confirming the new system, configure appropriate package repositories, apply updates, and configure local DNS for the new hostname. The old Samsung disk can remain untouched until the restored environment is confirmed working.

## 11. Reconnect backup storage and restore guests

Reconnect the external backup drive and inspect it:

```bash
lsblk -d -o NAME,SIZE,MODEL,SERIAL
zpool import
```

Import the existing pool without recreating it:

```bash
zpool import sata
```

If ZFS reports that another system last accessed it, confirm the old installation is shut down and the drive is not in use elsewhere. In this reinstall scenario, the pool belonged to the previous host identity; after confirming that, import it with:

```bash
zpool import -f sata
```

Check its health and backup directory, then register the backup files in Proxmox:

```bash
zpool status sata
ls /sata/pre-reinstall/dump

pvesm add dir sata-backups \
  --path /sata/pre-reinstall \
  --content backup \
  --is_mountpoint /sata \
  --create-base-path 0 \
  --create-subdirs 0
```

The storage path is the **parent of `dump`**, not `dump` itself. Use your actual backup directory and avoid adding a duplicate storage ID if it already exists.

Restore guest disks to **`local-zfs`**. Review guest networking, referenced ISO images, cloud-init snippets, and hardware passthrough before starting guests. Leave autostart disabled until the restored configuration is checked.

## Troubleshooting from this installation

| Symptom | What to check |
|---|---|
| No network boot entry | Enable UEFI Network Stack and IPv4 PXE Support, save changes, and restart with Ethernet connected. Verify the physical NIC's boot support. |
| Two identical-looking PXE entries | The machine has two NICs. Select the connected port and match that port's MAC in dnsmasq and the answer file. |
| HTTP works, but firmware cannot find PXE | Check proxy DHCP, firewall rules, guest Wi-Fi/client isolation, and Wi-Fi-to-wired broadcasts. Try wired Ethernet on the Mac. |
| dnsmasq reports permission denied | Run it with `sudo`. Mac administrator authentication is separate from Proxmox credentials. |
| TFTP cannot find `snponly.efi` | Check the absolute TFTP root and use the architecture-specific iPXE download path. |
| iPXE starts but the menu does not appear | Use the iPXE shell to run DHCP and chain the HTTP script manually. |
| Installer cannot find its ISO | Preserve both generated initrd directives, including the ISO loaded as `proxmox.iso`; verify the filename and HTTP responses. |
| Server powers off after installation | This is intentional with `reboot-mode = "power-off"`. Boot the target NVMe and verify the new OS. |
| Restart returns to “Starting PXE over IPv4” | Network remains first in firmware boot order. Move the new NVMe entry ahead of PXE. |
| Boot shows `/dev/mapper/pve-root` and missing `tank`/`sata` imports | In this setup, that identified the old Samsung LVM installation. Select the Lexar entry; do not recreate the missing pools. |
| Container backup fails reading `/var/tmp/vzdumptmp...` | Our root-only umask made temporary directories inaccessible to unprivileged-container backup workers. Running the backup command with `umask 022` fixed it while the destination's parent remained mode 700. |
| Answer-file HTTP retrieval fails with a static server | This guide embeds the answer in the ISO. Proxmox's separate HTTP answer-fetch mode uses a POST request and needs a compatible endpoint, not just Python's static file server. |

## What was verified

The actual homelab successfully completed the Wi-Fi PXE test, installed Proxmox unattended onto the Lexar, and booted with ZFS root. The final checks confirmed the intended hostname and IP, a healthy `rpool`, active `local-zfs`, and a working Proxmox web interface. The external `sata` pool was subsequently imported and its verified backups were visible.

No mirror redundancy was added: this design uses one NVMe for the OS and guest storage, with separate backups on the external drive.

## References

- [Proxmox automated installation](https://pve.proxmox.com/wiki/Automated_Installation)
- [Proxmox installer source and preparation tool](https://github.com/proxmox/pve-installer)
- [Proxmox ISO downloads](https://www.proxmox.com/en/downloads/proxmox-virtual-environment/iso)
- [iPXE chainloading](https://ipxe.org/howto/chainloading)
- [iPXE boot files](https://boot.ipxe.org/)
- [dnsmasq manual](https://thekelleys.org.uk/dnsmasq/docs/dnsmasq-man.html)
