# Proxmox VE: Windows Network & Guest Agent Configuration

This guide covers how to enable networking and system optimization for Windows Server 2016/2019 VMs after the initial OS installation.

---

## 1. The Missing Network Driver (NetKVM)
By default, Proxmox uses the **VirtIO (paravirtualized)** network bridge for maximum performance. Windows Server does not have this driver built-in, which results in "No Internet" and an "Unknown Ethernet Controller" in Device Manager.

### Option A: Automatic Installation (Recommended)
The easiest way to fix networking and all other missing system drivers at once is using the VirtIO guest tools installer.

1.  Open **File Explorer** inside the VM.
2.  Navigate to the **VirtIO-Win CD Drive**.
3.  Double-click `virtio-win-gt-x64.msi`.
4.  Proceed through the installation wizard. This will install:
    * **NetKVM:** The network driver.
    * **Balloon:** Memory management driver.
    * **QEMU Guest Agent:** For Proxmox-to-VM communication.
    * **VioSerial:** Serial driver for the guest agent.



### Option B: Manual Network Driver Update
If you only want to install the network driver:
1.  Right-click the **Start** button > **Device Manager**.
2.  Expand **Other devices**.
3.  Right-click **Ethernet Controller** > **Update driver**.
4.  Select **Browse my computer for drivers**.
5.  Point the path to your VirtIO CD Drive: `D:\NetKVM\2k19\amd64` (Replace `2k19` with `2k16` if applicable).
6.  Click **Next** to install.

---

## 2. Enabling QEMU Guest Agent
The Guest Agent allows the Proxmox host to exchange information with the Windows VM (like showing the IP address in the Proxmox UI and allowing graceful shutdowns).

### Step 1: Install the Service (Inside Windows)
If you ran the `.msi` installer in Option A, this is already done. If not, run `guest-agent\qemu-ga-x86_64.msi` from the VirtIO CD.

### Step 2: Enable in Proxmox (Host Level)
1.  Shut down the VM.
2.  In the Proxmox Web UI, select your VM.
3.  Go to the **Options** tab.
4.  Find **QEMU Guest Agent**.
5.  Double-click it, check the **Enabled** box, and click **OK**.
6.  Start the VM.



---

## 3. Post-Install Checklist
| Status | Component | Purpose |
| :--- | :--- | :--- |
| [ ] | **NetKVM** | Enables 10Gbps+ virtual networking. |
| [ ] | **QEMU GA** | Provides IP visibility in Proxmox Summary tab. |
| [ ] | **VioStor/VioSCSI** | Ensures high-speed disk I/O. |
| [ ] | **RDP Enabled** | Allows remote management without the Proxmox console. |

