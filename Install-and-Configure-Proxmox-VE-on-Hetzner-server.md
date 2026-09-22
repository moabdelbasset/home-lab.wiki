# Install and Configure Proxmox VE on a Hetzner Server

This page records my installation of Debian 13 Trixie using Hetzner installimage, followed by installation of the Proxmox VE kernel.

> **Work in progress:** Debian is installed and the Proxmox kernel packages have been installed. The package upgrade reported a GRUB error that still needs investigation. Booting the new kernel and installing the full Proxmox VE management stack have not yet been confirmed.

## References

- [Hetzner: Install and Configure Proxmox VE](https://community.hetzner.com/tutorials/install-and-configure-proxmox_ve/)
- [Proxmox: Install Proxmox VE on Debian 13 Trixie](https://pve.proxmox.com/wiki/Install_Proxmox_VE_on_Debian_13_Trixie)

## Prerequisites

- A [Hetzner dedicated server](https://www.hetzner.com/sb/).
- Access to [Hetzner Robot](https://robot.hetzner.com/server).
- Two NVMe disks for the RAID1 configuration below.
- An SSH client.

> Installing this disk layout erases both selected disks. The IP address and hostname shown below belong to this installation; substitute your own when following it.

## 1. Activate Rescue

Log in to Hetzner Robot and open the server list.

![Hetzner Robot server list](https://github.com/user-attachments/assets/ee2fbf3e-12ee-48e8-9bf0-a4325fa748fb)

Select the server.

![Select the server](https://github.com/user-attachments/assets/2a998f52-c5a4-4e3b-9cf8-72dbe3b234c9)

Open **Rescue**, choose **Linux**, and click **Activate Rescue System**. Save the displayed root password privately.

![Activate Linux Rescue](https://github.com/user-attachments/assets/d673bf77-66b5-44ca-970b-f20ee92db1d8)

Activation schedules Rescue for the next boot; it does not restart the server. Reboot the server, using Robot's Reset option if necessary, then connect using the Rescue password:

```bash
ssh root@162.55.94.253
```

![Rescue login information](https://github.com/user-attachments/assets/0cdf02e5-acd8-494c-accb-37ce6a535e45)

## 2. Install Debian 13 Trixie

In the Rescue SSH session, run:

```bash
installimage
```

Choose **Debian**.

![Choose Debian](https://github.com/user-attachments/assets/5d376883-426d-4afe-9432-df02dd787afb)

Choose **Debian-1305-trixie**, the image available during this installation.

![Choose the Trixie image](https://github.com/user-attachments/assets/17afb4de-f38e-4694-a1ce-ae8f5c181b1d)

Press Enter to continue.

![Continue to configuration](https://github.com/user-attachments/assets/c839f34f-7047-4b3a-97f8-ad51164a132f)

Configure the disks, RAID, hostname, and partitions as recorded in my installation notes:

```text
DRIVE1 /dev/nvme0n1
DRIVE2 /dev/nvme1n1

SWRAID 1
SWRAIDLEVEL 1

HOSTNAME pve-hetzner.aymantech.net

BOOTLOADER grub

PART /boot ext4 2G
PART swap swap 8G
PART / ext4 all
```

Keep the selected Debian `IMAGE` path. Replace the existing partition entries rather than adding a second layout. This uses Linux software RAID1 and ext4, not ZFS. The full saved installimage configuration and actual partition sizes have not been included in the command transcript.

Press **F2** and save.

![Save configuration](https://github.com/user-attachments/assets/f6c03fd1-a777-4664-a9c4-615a3c6ca47a)

Press **F10**, then confirm installation and the disk-erasure prompts.

![Confirm installation](https://github.com/user-attachments/assets/d66059e9-cbda-4208-ac4b-99cb49a57572)

After installation completes, run:

```bash
reboot
```

![Debian installation completed](https://github.com/user-attachments/assets/60838cdf-983e-4ea8-bd04-d70b3f24b902)

Reconnect over SSH to the installed Debian system. All subsequent commands run as root on Debian, not inside Rescue.

## 3. Verify Debian and the root filesystem

```bash
cat /etc/os-release
```

Output:

```text
PRETTY_NAME="Debian GNU/Linux 13 (trixie)"
NAME="Debian GNU/Linux"
VERSION_ID="13"
VERSION="13 (trixie)"
VERSION_CODENAME=trixie
DEBIAN_VERSION_FULL=13.5
ID=debian
HOME_URL="https://www.debian.org/"
SUPPORT_URL="https://www.debian.org/support"
BUG_REPORT_URL="https://bugs.debian.org/"
```

```bash
findmnt /
```

Output:

```text
TARGET SOURCE   FSTYPE OPTIONS
/      /dev/md2 ext4   rw,relatime
```

The root filesystem is ext4 on the installed RAID device `/dev/md2`.

## 4. Check hostname resolution

I edited the hosts file:

```bash
vi /etc/hosts
```

The final file contents were not captured in the transcript. I verified name resolution with:

```bash
hostname --fqdn
hostname --ip-address
```

Output:

```text
pve-hetzner.aymantech.net
2a01:4f8:271:2786::2 162.55.94.253
```

## 5. Install repository prerequisites

```bash
apt update
apt install wget ca-certificates
```

Relevant output (download listings omitted):

```text
69 packages can be upgraded. Run 'apt list --upgradable' to see them.
wget is already the newest version (1.25.0-2).
ca-certificates is already the newest version (20250419).
Summary:
  Upgrading: 0, Installing: 0, Removing: 0, Not Upgrading: 69
```

## 6. Add the Proxmox signing key and repository

```bash
wget https://enterprise.proxmox.com/debian/proxmox-archive-keyring-trixie.gpg \
  -O /usr/share/keyrings/proxmox-archive-keyring.gpg
```

Relevant output:

```text
HTTP request sent, awaiting response... 200 OK
Length: 2372 (2.3K) [application/octet-stream]
Saving to: ‘/usr/share/keyrings/proxmox-archive-keyring.gpg’
```

Create the no-subscription repository definition:

```bash
cat > /etc/apt/sources.list.d/proxmox.sources <<'EOF'
Types: deb
URIs: http://download.proxmox.com/debian/pve
Suites: trixie
Components: pve-no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
EOF
```

This command completed without printed output.

## 7. Update packages

```bash
apt update
apt full-upgrade
```

Relevant output:

```text
83 packages can be upgraded. Run 'apt list --upgradable' to see them.
```

```text
Summary:
  Upgrading: 83, Installing: 1, Removing: 0, Not Upgrading: 0
  Download size: 168 MB
  Space needed: 112 MB / 949 GB available
  └─ in /boot:  75.8 MB / 897 MB available

Continue? [Y/n] Y
```

### Bootloader warning encountered

The upgrade continued, but configuring the EFI GRUB package produced this error:

```text
Setting up grub-efi-amd64 (2.12-9+pmx2) ...
Installing for x86_64-efi platform.
grub-install: error: cannot find EFI directory.
Failed: grub-install --target=x86_64-efi --force-extra-removable --no-nvram
WARNING: Bootloader is not properly installed, system may not be bootable
```

**This is unresolved.** A generated GRUB menu does not prove the bootloader was installed successfully. The current boot mode and EFI mount configuration must be checked before the next reboot. The warning alone does not establish the cause.

## 8. Install the Proxmox kernel

```bash
apt install proxmox-default-kernel
```

Relevant output:

```text
Installing:
  proxmox-default-kernel

Installing dependencies:
  proxmox-kernel-7.0  proxmox-kernel-7.0.14-19-pve-signed  pve-firmware

Suggested packages:
  linux-image

REMOVING:
  firmware-bnx2x

Summary:
  Upgrading: 0, Installing: 4, Removing: 1, Not Upgrading: 0
  Download size: 362 MB
  Space needed: 1,593 MB / 949 GB available

Continue? [Y/n] Y
```

Output excerpts from kernel configuration:

```text
Setting up pve-firmware (3.18-6) ...
Setting up proxmox-kernel-7.0.14-19-pve-signed (7.0.14-19) ...
Examining /etc/kernel/postinst.d.
run-parts: executing /etc/kernel/postinst.d/initramfs-tools 7.0.14-19-pve /boot/vmlinuz-7.0.14-19-pve
update-initramfs: Generating /boot/initrd.img-7.0.14-19-pve
run-parts: executing /etc/kernel/postinst.d/zz-update-grub 7.0.14-19-pve /boot/vmlinuz-7.0.14-19-pve
Generating grub configuration file ...
Found linux image: /boot/vmlinuz-7.0.14-19-pve
Found initrd image: /boot/initrd.img-7.0.14-19-pve
```

```text
Setting up proxmox-kernel-7.0 (7.0.14-19) ...
Setting up proxmox-default-kernel (2.1.0) ...
```

The kernel package and initramfs are installed. Booting `7.0.14-19-pve` has not yet been verified.

## 9. Pending checks — not yet executed in this record

Before rebooting, collect:

```bash
[ -d /sys/firmware/efi ] && echo UEFI || echo BIOS
lsblk -f
cat /etc/fstab
findmnt /boot/efi
```

## 10. Rebooting the server and confirming kernel is installed

```bash
ssh root@162.55.94.253
Check:
uname -r
```

It must end in -pve before continuing.

## 11. Install Proxmox VE

```bash
apt install proxmox-ve postfix open-iscsi chrony
```

If Postfix asks for its configuration type, choose Local only for now. If asked for the system mail name, use:

```
pve-hetzner.aymantech.net
```

Disable the subscription-only repository if installed

```bash
if [ -f /etc/apt/sources.list.d/pve-enterprise.sources ]; then
  mv /etc/apt/sources.list.d/pve-enterprise.sources \
     /etc/apt/sources.list.d/pve-enterprise.sources.disabled
fi
```

## 12. Check the service and open the GUI

```bash
systemctl is-active pve-cluster pvedaemon pveproxy
```
All three should report active.

Access the Proxmox GUI `https://162.55.94.253:8006/`