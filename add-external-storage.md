# adding external 5tb usb storage to proxmox ve

this document covers two ways to add a 5tb external drive (`/dev/sdb`) to your proxmox host via the web gui.

## method a: lvm-thin (best for vm performance/snapshots)
use this if you primarily want to store virtual machine disks and need the ability to take **snapshots**.
*note: lvm-thin cannot store iso files or backup files directly.*

### steps:
1. **wipe the disk:** - go to **node > fisks**.
   - select `/dev/sdb` and click **wipe disk**.
2. **create lvm-thin:**
   - go to **node > disks > lvm-thin**.
   - click **create: thinpool**.
   - **disk:** select `/dev/sdb`.
   - **name:** e.g., `fast-external`.
   - **add storage:** checked.
3. **wait for completion:** - large drives (5tb) can take **5–15 minutes** to initialize over usb. the proxmox ui may seem "stuck," but the background task is creating metadata. do not refresh until the task log shows "ok".

