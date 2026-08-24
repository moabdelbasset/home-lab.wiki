
This guide provides remote SSH access to the Proxmox VE host through
Cloudflare Tunnel without exposing TCP port 22 on the router.

## Environment

| Component | Value |
| --- | --- |
| Proxmox node | `pve` |
| Proxmox LAN address | `192.168.178.41` |
| SSH port | `22` |
| Cloudflare Tunnel | `homelab` |
| Public SSH hostname | `ssh.aymantech.net` |
| Remote client used in this guide | Apple Silicon Mac |

No Cloudflare tunnel token, SSH private key, password, or other secret should
be stored in this repository.

## How the connection works

```mermaid
flowchart LR
    A[SSH on the Mac] --> B[cloudflared on the Mac]
    B --> C[Cloudflare Access]
    C --> D[Cloudflare Tunnel: homelab]
    D --> E[cloudflared connector in the homelab]
    E --> F[Proxmox 192.168.178.41:22]
```

The public hostname is not a conventional public SSH endpoint listening on
TCP port 22. The `cloudflared` client wraps the SSH connection for transport
through Cloudflare. Proxmox still performs the final SSH authentication using
its normal SSH keys or password configuration.

This means there are three distinct roles:

- Proxmox runs the SSH server, `sshd`, on port 22.
- The homelab `cloudflared` connector carries traffic from Cloudflare to
  Proxmox.
- The remote Mac runs `cloudflared access ssh` as an SSH proxy command.

## Prerequisites

- The `aymantech.net` domain is connected to Cloudflare.
- The `homelab` tunnel is healthy.
- The machine running the homelab connector can reach
  `192.168.178.41:22`.
- SSH is enabled on Proxmox.
- A Cloudflare Zero Trust organization and an identity provider or email
  one-time PIN login are configured.
- Homebrew is available on the Mac used for remote access.

From a machine inside the homelab, test that Proxmox is reachable:

```bash
nc -vz 192.168.178.41 22
```

On Proxmox, confirm that the SSH server is active:

```bash
systemctl status ssh
ss -lntp | grep ':22'
```

## Create the published SSH route

In the Cloudflare dashboard:

1. Open **Networks > Tunnels & Mesh**.
2. Select the `homelab` tunnel.
3. Open **Published application routes**.
4. Select **Add a published application route**.
5. Configure the route:

   | Setting | Value |
   | --- | --- |
   | Subdomain | `ssh` |
   | Domain | `aymantech.net` |
   | Path | Leave empty/default |
   | Service type | `SSH` |
   | Service address | `192.168.178.41:22` |

6. Save the route.

The completed route should display approximately as follows:

```text
ssh.aymantech.net  ->  ssh://192.168.178.41:22
```

Do not add a CIDR route or private hostname route for this connection method.
Those route types are for private-network access through the Cloudflare One
WARP client.
