# Adding External 5TB USB Storage to Proxmox VE

This document covers two ways to add a 5TB external drive (`/dev/sdb`) to your Proxmox host via the Web GUI.

## Method A: LVM-Thin (Best for VM Performance/Snapshots)
Use this if you primarily want to store Virtual Machine disks and need the ability to take **Snapshots**. 
*Note: LVM-Thin cannot store ISO files or Backup files directly.*

### Steps:
1. **wipe the disk:** - go to **node > fisks**.
   - select `/dev/sdb` and click **wipe disk**.
2. **create LVM-thin:**
   - go to **Node > Disks > LVM-Thin**.
   - click **Create: Thinpool**.
   - **disk:** Select `/dev/sdb`.
   - **name:** e.g., `fast-external`.
   - **add Storage:** Checked.
3. **wait for completion:** - Large drives (5TB) can take **5–15 minutes** to initialize over USB. The Proxmox UI may seem "stuck," but the background task is creating metadata. Do not refresh until the task log shows "OK".