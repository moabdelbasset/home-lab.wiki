# Proxmox VE: Windows Server 2016/2019 Installation Guide

## 1. Issue Description
During the Windows Server installation process on Proxmox VE, two primary roadblocks typically occur:
1.  **Compatibility Report Error:** A pop-up stating the computer started using installation media and suggests an upgrade path.
2.  **Missing Hard Drive:** The "Where do you want to install Windows?" list is empty because the Windows installer lacks the **VirtIO SCSI** drivers.

---

## 2. Required Configuration
To resolve these issues, the VM must be configured with a secondary virtual optical drive to host the drivers.

### Proxmox VM Hardware Setup
* **CD/DVD Drive 1:** Windows Server ISO (e.g., `Windows_Server_2019.iso`)
* **CD/DVD Drive 2:** VirtIO Drivers ISO (e.g., `virtio-win-0.1.xxx.iso`)
* **Hard Disk Bus:** `SCSI` (Recommended for performance)
* **SCSI Controller:** `VirtIO SCSI` or `VirtIO SCSI single`

---

## 3. Step-by-Step Resolution

### Phase A: Bypassing the Compatibility Error
1.  **Restart the Installer:** Close the error window and return to the main "Install Now" screen.
2.  **Select Custom Install:** When asked "Which type of installation do you want?", **always** select:
    > **Custom: Install Windows only (advanced)**
    *Selecting "Upgrade" will always trigger the compatibility error when booting from an ISO.*

### Phase B: Loading Storage Drivers
When the disk list appears empty, follow these steps to load the VirtIO driver:

1.  Click **Load Driver** at the bottom left of the window.
2.  Click **Browse** and navigate to the CD drive containing the **VirtIO-Win** ISO.
3.  Navigate to the following folder path:
    * `vioscsi` > `2k16` (for Server 2016) or `2k19` (for Server 2019) > `amd64`
4.  Click **OK**. The "Red Hat VirtIO SCSI pass-through controller" driver will appear.
5.  Click **Next**. Your virtual hard drive should now be visible and selectable.



---

## 4. Post-Installation Optimization
Once Windows is installed, you must install the remaining drivers (Network, Guest Agent) for the VM to function correctly.

1.  Open **File Explorer** inside the new Windows VM.
2.  Open the **VirtIO-Win CD Drive**.
3.  Run the installer: `virtio-win-gt-x64.msi`.
4.  Follow the prompts to install all paravirtualized drivers and the **QEMU Guest Agent**.





