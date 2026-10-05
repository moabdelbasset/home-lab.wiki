This page include all the time taken in manual tasks I did in Proxmox homelab

| Phase | Manual task | Estimated elapsed time |
|---|---|---:|
| Preparation | Verify backups, ISO, storage layout, network details, and credentials | 15–30 min |
| PVE installation | Install Proxmox VE and select ZFS instead of LVM | 30–60 min |
| Initial access | Configure management networking and confirm web/SSH access | 10–20 min |
| SSH keys | Add administrator SSH public keys and test login | 5–10 min |
| Post-install | Run and verify the post-install script | 15–40 min |
| Subscription setup | Configure the no-subscription repository and disable the subscription warning | 5–10 min |
| Updates | Update PVE packages and reboot if needed | 15–40 min |
| Networking | Create `vmbr1`, configure the interface or VLAN, and test connectivity | 15–30 min |
| VM restoration | Select backups, configure storage/network mappings, and restore VMs | Depends on backup size |
| Cloudflare Tunnel | Install `cloudflared`, configure the tunnel and service, and test routes | 15–45 min |
| Validation | Check storage, bridges, VMs, SSH, backups, DNS, tunnel, and external access | 20–40 min |
| Documentation | Record IP addresses, VM IDs, storage settings, changes, and exceptions | 10–20 min |
| **Total** | Excluding VM restoration time | **3–6 hours plus VM restoration time** |

