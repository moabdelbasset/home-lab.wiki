# AOOSTAR GEM10 - Installing an Additional NVMe SSD

## Overview

This document describes the procedure for installing an additional NVMe SSD in the AOOSTAR GEM10 Mini PC running Proxmox VE.

**Tested Hardware**

| Component | Value |
|-----------|-------|
| Mini PC | AOOSTAR GEM10 |
| CPU | AMD Ryzen 7 6800H |
| Operating System | Proxmox VE |
| Existing SSD | 512 GB NVMe (OS Disk) |
| New SSD | Lexar NM790 2 TB PCIe Gen4 NVMe |

---

# Prerequisites

- Phillips screwdriver
- M.2 2280 NVMe SSD
- Anti-static precautions (recommended)

> **Note**
>
> The AOOSTAR GEM10 supports multiple M.2 NVMe SSDs. The primary SSD is installed under the thermal pad, while additional slots are located on the opposite side of the motherboard.

---

# Step 1 - Shut Down the System

Power off the system completely.

Disconnect:

- Power adapter
- Ethernet cable
- USB devices
- HDMI/Display cables

---

# Step 2 - Remove the Bottom Cover

1. Turn the device upside down.
2. Remove the four bottom screws.
3. Carefully lift the bottom cover.

<img width="1152" height="1536" alt="image" src="https://github.com/user-attachments/assets/4ed1745c-d11a-4498-8328-183cc3fec202" />


> **Warning**
>
> The bottom cover contains a cooling fan connected to the motherboard.
>
> Do **not** pull the cover away forcefully.

---

# Step 3 - Remove the Motherboard (Optional)

Since the additional NVMe slots are mounted on the opposite side of the motherboard:

1. Remove the motherboard mounting screws.
2. Disconnect any ribbon cables if necessary.
3. Carefully lift and flip the motherboard.

<img width="1152" height="1536" alt="image" src="https://github.com/user-attachments/assets/93b3c6dc-0040-437c-8492-9dd798616a29" />

---

# Step 4 - Install the New NVMe SSD

Locate the empty M.2 2280 slot.

1. Remove the retaining screw.
2. Insert the SSD at approximately a 30° angle.
3. Push the SSD fully into the connector.
4. Press it down flat.
5. Secure it with the retaining screw.

Example:

<img width="1152" height="1536" alt="image" src="https://github.com/user-attachments/assets/86373a32-6845-4244-8330-4ecd86face8c" />

---

# Step 5 - Thermal Pad (Optional)

If a spare thermal pad is available:

- Place it on top of the newly installed SSD before reassembling the system.

This improves heat dissipation during sustained workloads.

---

# Step 6 - Reassemble

1. Flip the motherboard back into the chassis.
2. Reinstall all motherboard screws.
3. Reconnect the fan cable.
4. Reinstall the bottom cover.
5. Tighten all screws.

---

# Step 7 - Boot the System

Reconnect power and boot the system.

---

# Step 8 - Verify the Disk

List block devices:

```bash
lsblk
```

Example output:

```text
nvme0n1   1.9T
nvme1n1 476.9G
```

In this example:

- `nvme1n1` is the existing Proxmox system disk.
- `nvme0n1` is the newly installed 2 TB Lexar NM790 SSD.

---

Display NVMe devices:

```bash
nvme list
```

Example:

```text
Node         SN         Model
/dev/nvme0n1 XXXXXXXX   Lexar NM790 2TB
/dev/nvme1n1 XXXXXXXX   Existing OS SSD
```

---

Check SMART information:

```bash
nvme smart-log /dev/nvme0
```

Verify:

- Temperature
- Critical warnings
- Available spare
- Percentage used
- Data units read/written

---

# Optional - Initialize the Disk in Proxmox

## Using the Web UI

Navigate to:

```
Datacenter
 └── Node
      └── Disks
```

Select the new NVMe disk.

Initialize it using **GPT**.

Then choose one of the following storage types:

- LVM
- LVM-Thin (recommended for VM disks)
- ZFS
- Directory

---

# Recommended Configuration

For Proxmox VM storage:

```
Storage Type:
LVM-Thin
```

Suggested storage name:

```
fastnvme
```

This provides:

- Thin provisioning
- High-performance VM storage
- Native Proxmox integration

---

# Verification Checklist

- [ ] SSD physically installed
- [ ] Motherboard reassembled
- [ ] Fan cable reconnected
- [ ] System boots successfully
- [ ] `lsblk` shows the new disk
- [ ] `nvme list` displays the new SSD
- [ ] SMART status is healthy
- [ ] Disk initialized in Proxmox (if required)

---

# Troubleshooting

## SSD not detected

- Verify the SSD is fully inserted.
- Ensure the retaining screw is installed.
- Confirm the SSD is an **NVMe PCIe** drive (M.2 SATA drives are not supported).

---

## System does not boot

- Verify the fan cable and ribbon cables are connected.
- Ensure no motherboard mounting screws are missing.
- Reseat the motherboard if necessary.

---

## Disk appears in BIOS but not in Linux

Rescan NVMe devices:

```bash
nvme list
```

Check kernel messages:

```bash
dmesg | grep nvme
```

---

# References

- AOOSTAR GEM10 Hardware Manual
- Proxmox VE Documentation
- NVMe CLI Documentation