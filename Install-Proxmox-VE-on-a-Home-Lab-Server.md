# Install Proxmox VE on Home Lab Server
This guide explains howw to install Proxmox VE on a dedicated home-labs server

## Requirements
- Server with minimum 8GB ram and CPU with virtualization support
- Ethernet Network connection
- USB flash drive

## Step 1: Download Proxmox VE
1. Go to `https://www.proxmox.com`
2. Download the latest Proxmox VE iso version

## Step 2: Create a Bootable USB
1. Go to `etcher.balena.io`
2. Click on **Download Etcher**
3. Choose the Asset according to the OS and Arch type
4. Click **Download**

## Step 3: Boot the Server from USB
1. Insert the USB drive to the server
2. Power on the server
3. presh `F12` to enter the BIOS/UEFI menu.
4. Select the USB as boot device

## Step 4: Install Proxmox VE
1. Select **Install Proxmox VE**
2. Accept the License agreement
3. Choose the target disk
4. Select the country, timezone and keyboard layout
5. Set the root password and the admin mail address
6. Configure the network
7. Review the summary
8. Click install

## Step 5: Access the web interface
1. After installation completes, reboot the server.
2. Remove the USB from the server.
3. Once the server boots access the proxmox ve using the url: `https://<YOUR_IP>:8006`