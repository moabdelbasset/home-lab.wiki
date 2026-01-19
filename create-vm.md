# Creating a Virtual Machine on Proxmox VE

This guide covers the essential steps to provision a new Virtual Machine (VM) using the Proxmox web interface.

---

## Prerequisites
* Access to the Proxmox Web UI (usually https://pve.aymantech.net:8006).
* An ISO image uploaded to your local storage (e.g., Ubuntu, Debian, or Windows).
* Sufficient CPU, RAM, and Disk space available on the node.

---

## Step-by-Step Instructions

### 1. Launch the Wizard
Click the blue "Create VM" button in the top right corner of the Proxmox interface.

### 2. General Settings
* Node: Select the physical server where the VM will live.
* VM ID: Proxmox assigns this automatically (e.g., 100, 101).
* Name: Give your VM a recognizable name (e.g., web-server-01).

### 3. OS Selection
* Select "Use CD/DVD disc image file (ISO)".
* Storage: Select the storage location (usually local).
* ISO Image: Choose the operating system installer you uploaded earlier.

### 4. System and Disks
* System: For most Linux VMs, leave the defaults. For Windows, ensure "Qemu Agent" is checked.
* Disks:
    * Bus/Device: SCSI is recommended for performance.
    * Disk size: Allocate space based on your needs (e.g., 32GB).
    * Discard: Check this if you are using an SSD to enable TRIM support.

### 5. CPU and Memory
* CPU:
    * Cores: Assign based on workload.
    * Type: Set to "host" for the best performance if you aren't planning to live-migrate between different CPU architectures.
* Memory: Set your RAM (e.g., 2048 for 2GB). Uncheck "Ballooning" if you want to guarantee the full RAM amount to the VM.

### 6. Network
* Bridge: Usually vmbr0.
* Model: Use "VirtIO (paravirtualized)" for the best performance on Linux.

---

## Finalizing the Setup

1. Review your settings in the Confirm tab.
2. Click Finish.
3. Select your new VM from the left-hand sidebar.
4. Go to the Console tab and click Start Now to begin the OS installation.

Note: After installing your OS, install the qemu-guest-agent inside the VM to allow Proxmox to see the VM IP address and shut it down gracefully.