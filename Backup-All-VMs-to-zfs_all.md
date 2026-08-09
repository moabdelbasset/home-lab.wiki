This page documents the manual procedure for backing up all VMs and containers on the Proxmox node (`pve.aymantech.net`), followed by the automated script that replaces it.

## Overview

- **Node:** pve.aymantech.net (Proxmox VE 9.2.3, single node)
- **Target storage:** `zfs_all` (dir storage on the ZFS pool)
- **Tool:** `vzdump` (built into Proxmox)
- **Scope:** All VMs and LXC containers on the node

## Manual Procedure

### 1. Verify the target storage is available

```bash
pvesm status
```

Confirm `zfs_all` is listed as `active` and has enough free space for the backups.

### 2. Verify the storage accepts backups

```bash
pvesm status --content backup
```

`zfs_all` must appear in this list. If it does not, enable backup content on it:

```bash
pvesm set zfs_all --content backup
```

(Add other content types to the list if the storage already serves them, e.g. `--content backup,iso,vztmpl`.)

### 3. Run the backup

```bash
vzdump --all --compress gzip --storage zfs_all
```

What the flags do:

- `--all` — back up every VM and container on the node
- `--compress gzip` — compress backups with gzip (`zstd` is faster and compresses better; worth considering)
- `--storage zfs_all` — write backup files to the `zfs_all` storage

By default vzdump uses **snapshot mode**, so running VMs are backed up without downtime.

### 4. Verify the backups

```bash
pvesm list zfs_all --content backup
```

Each guest should have a fresh `vzdump-*` file with today's timestamp.

## Automated Script

The manual steps above are automated in [`[scripts/backup-all-vms.sh](https://claude.ai/blob/main/scripts/backup-all-vms.sh)`](../blob/main/scripts/backup-all-vms.sh).

The script adds on top of the plain manual command:

- Pre-flight checks (running on a Proxmox node, storage exists and is active, backup content enabled)
- Warning when the target storage is over 80% full
- Logging to `/var/log/vm-backups/backup_<timestamp>.log`
- Retention with `--prune-backups keep-last=5` so old backups are pruned automatically
- Post-run listing of backups for verification

### Usage

```bash
# Default: backup everything to zfs_all with gzip, keep last 5
./backup-all-vms.sh

# Override settings via environment variables
STORAGE=sata KEEP_LAST=7 COMPRESS=zstd ./backup-all-vms.sh
```

### Scheduling

To run nightly at 02:00 via cron on the node:

```bash
crontab -e
# Add:
0 2 * * * /root/scripts/backup-all-vms.sh >> /var/log/vm-backups/cron.log 2>&1
```

Alternatively, Proxmox has a built-in scheduler (Datacenter → Backup) which is the more idiomatic option for pure vzdump jobs — the script approach is used here to keep everything in version control and consistent with the rest of the automation in this repo.

## Notes / Future Improvements

- Consider switching `gzip` → `zstd` for faster backups and smaller files
- Consider replicating backups from `tank`-backed storage to the `sata` pool for redundancy (a second copy on a different physical disk)
- Add email or webhook notification on failure