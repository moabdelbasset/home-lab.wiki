# Migrate Proxmox backups between directory storages

This guide migrates existing Proxmox VE `vzdump` backup files from one
Directory storage to another. It begins with a single backup so the paths and
procedure can be validated before automating the complete migration.

The example environment uses:

| Purpose | Storage ID | Backup directory |
| --- | --- | --- |
| Source | `external1tb` | `/mnt/pve/external1tb/dump` |
| Destination | `zfs_all` | `/tank/all/dump` |

Both Proxmox storage definitions must support the `backup` content type. The
destination in this example is a Proxmox Directory storage located on ZFS.

> **Important:** Temporarily disable scheduled jobs under **Datacenter >
> Backup** before copying. Do not remove the old backups until the copied files
> have been verified and a restore has been tested.

## Find every backup and its physical path

Run this single command in the Proxmox host shell:

```bash
pvesm list external1tb --content backup | awk 'NR > 1 {print $1}' | while read -r volume; do printf '%s -> %s\n' "$volume" "$(pvesm path "$volume")"; done
```

Example output:

```text
external1tb:backup/vzdump-qemu-100-2026_07_31-23_45_41.vma.gz -> /mnt/pve/external1tb/dump/vzdump-qemu-100-2026_07_31-23_45_41.vma.gz
```

The value before `->` is the Proxmox volume ID. The value after it is the real
filesystem path.

## Manually migrate one backup

First ensure that no backup process is active:

```bash
pgrep -a -x vzdump
```

No output means no `vzdump` process is running.

The following example copies VM 100's backup. Replace `BACKUP_FILE` if testing
with another archive:

```bash
BACKUP_FILE='vzdump-qemu-100-2026_07_31-23_45_41.vma.gz'
SOURCE_FILE="/mnt/pve/external1tb/dump/$BACKUP_FILE"
TARGET_FILE="/tank/all/dump/$BACKUP_FILE"

rsync -aHAX --numeric-ids --partial-dir=.rsync-partial --info=progress2 \
  "$SOURCE_FILE" "$TARGET_FILE"
```

This copies rather than deletes the original. If interrupted, rerun the same
command; rsync will reuse its partial transfer.

Verify that the source and destination contain identical data:

```bash
if cmp --silent "$SOURCE_FILE" "$TARGET_FILE"; then
  echo 'Verification successful: the files are identical.'
else
  echo 'Verification failed: keep the source and repeat the copy.' >&2
fi
```

Confirm that Proxmox recognizes the copied archive:

```bash
pvesm list zfs_all --content backup --vmid 100
```

It should also appear under **pve > zfs_all > Backups** in the web interface.
Test a restore before proceeding with source-storage retirement.

## Migrate all backups with the script

After the one-file test succeeds, use
[`migrate-proxmox-backups.sh`](../blob/main/migrate-proxmox-backups.sh) to copy
and verify the complete backup directory.

The script:

- Confirms that `external1tb` and `zfs_all` are active.
- Resolves both physical paths through `pvesm`.
- Refuses to start while `vzdump` is running.
- Confirms that sufficient destination space is available.
- Copies archive files, notes, logs, and other backup metadata with `rsync`.
- Supports interrupted-transfer recovery.
- Checksum-verifies every source file after copying.
- Preserves backups that already exist only on `zfs_all`.
- Never deletes the source backups.

Copy the script to the Proxmox host from the workstation:

```bash
scp migrate-proxmox-backups.sh root@192.168.178.41:/root/
```

Preview the operation without changing files:

```bash
/root/migrate-proxmox-backups.sh --dry-run
```

Start the migration:

```bash
/root/migrate-proxmox-backups.sh
```

Review the source and destination displayed by the script, then type `MIGRATE`
when prompted. Because the final verification reads every byte from both
copies, it can take a significant amount of time.

## Complete the migration

After the script reports success:

1. Open **pve > zfs_all > Backups** and confirm that all archives are listed.
2. Restore at least one backup to prove that it is usable.
3. Edit each job under **Datacenter > Backup** and select `zfs_all` as its
   storage.
4. Run one new backup and verify its completion.
5. Keep `external1tb` unchanged until the restore test and new backup both
   succeed.

An NVMe inside the same server is convenient but is not an off-host backup.
Keep another copy offline or on a separate system to protect against complete
host loss, theft, or pool-wide failure.
