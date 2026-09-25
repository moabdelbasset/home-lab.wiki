How the Hetzner dedicated Proxmox server exposes its VMs and management UI through **Cloudflare Tunnel** and **Cloudflare Zero Trust (Access + WARP)**, without opening inbound ports on the public IP.
 
> **Secrets policy:** tunnel tokens, credentials, and API keys are **never** stored in this wiki. Tokens can be viewed or rotated from the Cloudflare dashboard.
 
---
 
## Table of contents
 
1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Inventory](#inventory)
4. [Proxmox host networking (vmbr1 NAT)](#proxmox-host-networking-vmbr1-nat)
5. [cloudflared connector (LXC 110)](#cloudflared-connector-lxc-110)
6. [Cloudflare Tunnel configuration](#cloudflare-tunnel-configuration)
7. [Public application: Proxmox UI](#public-application-proxmox-ui)
8. [Private network access with WARP](#private-network-access-with-warp)
9. [Verification](#verification)
10. [Operations](#operations)
11. [Troubleshooting](#troubleshooting)
12. [Recovery / break-glass](#recovery--break-glass)
13. [Next steps](#next-steps)
---
 
## Overview
 
| Goal | Solution |
|---|---|
| VMs must not be exposed on the public IP | VMs live on a private NAT bridge `vmbr1` (`10.10.10.0/24`) |
| Hetzner must never see VM MAC addresses | Nothing except the host is attached to `vmbr0` |
| Browser access to Proxmox UI from anywhere | Cloudflare Tunnel public hostname + Cloudflare Access login |
| SSH / kubectl / oc access to VMs from laptop | Cloudflare WARP client + private network route through the tunnel |
| No inbound ports | `cloudflared` only makes **outbound** connections to Cloudflare |
 
---
 
## Architecture
 
```mermaid
flowchart LR
    subgraph Laptop
        B[Browser]
        W[Cloudflare One / WARP client]
    end
 
    subgraph CF[Cloudflare]
        A[Access<br/>email OTP]
        E[Edge / Gateway]
    end
 
    subgraph HZ[Hetzner dedicated server]
        subgraph PVE[Proxmox VE host]
            V0[vmbr0<br/>public IP]
            V1[vmbr1<br/>10.10.10.1/24<br/>NAT]
        end
        C[LXC 110 cloudflared<br/>10.10.10.5]
        VMs[VMs<br/>10.10.10.x]
    end
 
    B -- https://hz-pve.aymantech.net --> A --> E
    W -- 10.10.10.0/24 --> E
    E <-- outbound tunnel --> C
    C --> V1
    V1 --> VMs
    V1 -- MASQUERADE --> V0 --> Internet((Internet))
```
 
**Traffic flows**
 
- **Public hostname:** Browser → Cloudflare Access (login) → Tunnel → `cloudflared` → `https://10.10.10.1:8006`
- **Private network:** Laptop (WARP) → Cloudflare Gateway → Tunnel → `cloudflared` → any `10.10.10.x:port`
- **VM outbound internet:** VM → `vmbr1` → NAT (MASQUERADE) → `vmbr0` → Internet
---
 
## Inventory
 
| Item | Value |
|---|---|
| Server | Hetzner dedicated, Proxmox VE 9 |
| Public interface | `nic0` bridged into `vmbr0` (`<HETZNER_PUBLIC_IP>/26`) |
| Private bridge | `vmbr1` – `10.10.10.1/24` |
| VM subnet | `10.10.10.0/24`, gateway `10.10.10.1` |
| Storage | `local` (templates/ISOs), `local-zfs` (disks, snapshots) |
| Connector | LXC `110` `cloudflared` – `10.10.10.5` |
| Cloudflare domain | `aymantech.net` |
| Zero Trust team domain | `aymantech-lab.cloudflareaccess.com` |
| Tunnel name | `hetzner-pve` |
| Other tunnels | Home-lab tunnel (home LAN `192.168.178.0/24`) – independent, no CIDR overlap |
 
### Address plan
 
| IP | Host |
|---|---|
| `10.10.10.1` | Proxmox host (`vmbr1`) – UI on `:8006`, SSH on `:22` |
| `10.10.10.5` | `cloudflared` LXC |
| `10.10.10.10–.254` | VMs (assign statically or via DHCP) |
 
---
 
## Proxmox host networking (vmbr1 NAT)
 
**Never attach a VM or container to `vmbr0`.** It is bridged to the physical NIC; unknown MAC addresses on Hetzner's switch can trigger an abuse lock.
 
`/etc/network/interfaces` (relevant part):
 
```bash
auto vmbr0
iface vmbr0 inet static
    address <HETZNER_PUBLIC_IP>/26
    gateway <HETZNER_GATEWAY>
    bridge-ports nic0
    bridge-stp off
    bridge-fd 0
 
auto vmbr1
iface vmbr1 inet static
    address 10.10.10.1/24
    bridge-ports none
    bridge-stp off
    bridge-fd 0
    post-up   sysctl -w net.ipv4.ip_forward=1
    post-up   iptables -t nat -A POSTROUTING -s 10.10.10.0/24 -o vmbr0 -j MASQUERADE
    post-down iptables -t nat -D POSTROUTING -s 10.10.10.0/24 -o vmbr0 -j MASQUERADE
```
 
Persistent IP forwarding:
 
```bash
echo "net.ipv4.ip_forward=1" > /etc/sysctl.d/99-forward.conf
sysctl --system
ifreload -a
```
 
Verify:
 
```bash
ip -br addr show vmbr1                              # 10.10.10.1/24
iptables -t nat -L POSTROUTING -n -v | grep 10.10.10  # MASQUERADE rule
cat /proc/sys/net/ipv4/ip_forward                   # 1
```
 
A backup of the original file is kept at `/root/interfaces.bak.<date>`.
 
---
 
## cloudflared connector (LXC 110)
 
An unprivileged Debian LXC on `vmbr1`. LXC containers in Proxmox are **persistent** (root disk on `local-zfs`), survive reboots, and auto-start (`--onboot 1`).
 
### Create the container
 
```bash
pveam update
pveam available --section system | grep debian
pveam download local debian-13-standard_<version>_amd64.tar.zst
 
pct create 110 local:vztmpl/debian-13-standard_<version>_amd64.tar.zst \
  --hostname cloudflared \
  --cores 1 --memory 512 --swap 256 \
  --rootfs local-zfs:4 \
  --net0 name=eth0,bridge=vmbr1,ip=10.10.10.5/24,gw=10.10.10.1 \
  --nameserver 1.1.1.1 \
  --unprivileged 1 --onboot 1 --start 1
```
 
### Install cloudflared
 
```bash
pct enter 110
apt update && apt -y upgrade && apt -y install curl ca-certificates
 
mkdir -p --mode=0755 /usr/share/keyrings
curl -fsSL https://pkg.cloudflare.com/cloudflare-main.gpg \
  | tee /usr/share/keyrings/cloudflare-main.gpg >/dev/null
echo 'deb [signed-by=/usr/share/keyrings/cloudflare-main.gpg] https://pkg.cloudflare.com/cloudflared any main' \
  > /etc/apt/sources.list.d/cloudflared.list
apt update && apt -y install cloudflared
cloudflared --version
```
 
### Connect to the tunnel
 
The tunnel is **dashboard-managed**: all routing config lives in Cloudflare; the container only holds the token.
 
```bash
cloudflared service install <TUNNEL_TOKEN>   # token from the dashboard – do not commit
systemctl enable --now cloudflared
systemctl status cloudflared --no-pager
journalctl -u cloudflared -n 20              # expect "Registered tunnel connection" x4
```
 
---
 
## Cloudflare Tunnel configuration
 
**Location:** Zero Trust → *Networks → Connectors → Cloudflare Tunnels → `hetzner-pve`*
 
### Published application routes (public hostnames)
 
| Hostname | Service | Options |
|---|---|---|
| `hz-pve.aymantech.net` | `HTTPS` → `10.10.10.1:8006` | *TLS → No TLS Verify* = **On** (Proxmox self-signed cert) |
 
The DNS record (proxied CNAME to the tunnel) is created automatically.
 
### CIDR routes (private networks)
 
| CIDR | Description |
|---|---|
| `10.10.10.0/24` | Hetzner vmbr1 |
 
---
 
## Public application: Proxmox UI
 
**Location:** Zero Trust → *Access controls → Applications → `Hetzner Proxmox`* (type: Self-hosted)
 
| Setting | Value |
|---|---|
| Destination | Public hostname `hz-pve.aymantech.net` (no path) |
| Browser-based RDP/SSH/VNC | Off |
| Policy | `Allow my email` – Action **Allow**, Include → Emails → owner email |
| Login method | One-time PIN |
| Session duration | 24 hours |
 
Access flow: `https://hz-pve.aymantech.net` → Cloudflare Access (email + OTP) → Proxmox login → UI and noVNC console work through the tunnel.
 
> Create the Access application **before** adding the public hostname to the tunnel, so the UI is never reachable without authentication.
 
---
 
## Private network access with WARP
 
### Dashboard settings
 
| Area | Location | Setting |
|---|---|---|
| Device enrollment | *Team & Resources → Devices → Management → Device enrollment permissions* | Allow owner email (policy `Allow my email`) |
| Gateway proxy | *Traffic controls → Traffic settings → Firewall* | Proxy **On** – TCP, UDP, ICMP |
| Split Tunnels | *Team & Resources → Devices → Device profiles → Default → Split Tunnels* | Mode **Include**: `10.10.10.0/24`, `aymantech-lab.cloudflareaccess.com` |
 
> **Why Include mode:** by default WARP *excludes* `10.0.0.0/8`, which would send `10.10.10.x` traffic around the tunnel. Include mode sends **only** lab traffic through Cloudflare; normal internet, home LAN and corporate VPN are untouched.
 
### Laptop enrollment (macOS)
 
1. Install the **Cloudflare One** client.
2. On first launch choose **Cloudflare One Client** (not *Private browsing*).
3. Team name: `aymantech-lab` → log in with email + OTP.
4. Approve the macOS VPN configuration / system extension prompts.
5. Toggle **Connected**.
---
 
## Verification
 
From the laptop with WARP connected:
 
```bash
curl -kI https://10.10.10.1:8006   # Proxmox responds over the private route
ssh root@10.10.10.1                # Proxmox host via tunnel
ping 10.10.10.5                    # cloudflared LXC (requires ICMP proxy)
```
 
From a browser (any network, WARP not required):
 
- `https://hz-pve.aymantech.net` → Access login → Proxmox login.
Dashboard: tunnel `hetzner-pve` shows **Healthy**.
 
---
 
## Operations
 
### Snapshots of the connector
 
```bash
pct snapshot 110 <name>          # e.g. before upgrades
pct listsnapshot 110
pct rollback 110 <name>
```
 
Existing snapshots: `tunnel-ok`, `phase5-ok`.
 
### Upgrade cloudflared
 
```bash
pct enter 110
apt update && apt -y install --only-upgrade cloudflared
systemctl restart cloudflared
```
 
### Add a new public service
 
1. Access → Applications → add a self-hosted app for `<name>.aymantech.net` with the `Allow my email` policy.
2. Tunnel `hetzner-pve` → Published application routes → add `<name>.aymantech.net` → `http(s)://10.10.10.x:<port>`.
### Add a new VM
 
- Network device: bridge **`vmbr1`** (never `vmbr0`).
- IP `10.10.10.x/24`, gateway `10.10.10.1`, DNS `1.1.1.1`.
- Reachable immediately over WARP; no tunnel change needed.
### Optional: high availability
 
Clone the connector and run the same tunnel token on it; Cloudflare load-balances across connectors.
 
```bash
pct clone 110 111 --hostname cloudflared-2 --full
pct set 111 --net0 name=eth0,bridge=vmbr1,ip=10.10.10.6/24,gw=10.10.10.1
pct start 111
```
 