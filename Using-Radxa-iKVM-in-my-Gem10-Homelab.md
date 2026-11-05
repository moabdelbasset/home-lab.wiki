
# Radxa iKVM — GEM10 Homelab Remote Management

<p align="center">
  <strong>Manage your GEM10 Homelab server directly from your laptop using Radxa iKVM.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Hardware-Radxa_KVM-blue?style=for-the-badge" alt="Radxa KVM">
  <img src="https://img.shields.io/badge/Server-GEM10-green?style=for-the-badge" alt="GEM10">
  <img src="https://img.shields.io/badge/Access-Browser_Based-orange?style=for-the-badge" alt="Browser Based">
</p>

---

## Overview

This guide demonstrates how to use **Radxa as a iKVM (Keyboard, Video, Mouse) device** to remotely manage my **GEM10 Homelab server**.

Using Radxa KVM, I can access the server's display and interact with it using my laptop's keyboard and mouse.

### Reference

- **KVM Web Interface:** [linkr.now](https://linkr.now/)

---

## Hardware Connection

Connect the devices using the configuration below.

<p align="center">
  <img src="https://github.com/user-attachments/assets/7bd81844-ac6b-4ca3-89f2-eeecdcd1534d" alt="Radxa KVM connection diagram" width="550">
</p>

### Connection Steps

1. Connect the **GEM10 HDMI output** to the **Radxa HDMI input**.
2. Follow **Option 1** in the connection diagram.
3. Connect the **Radxa to the GEM10 server** using USB.
4. Connect the **Radxa to your laptop** using a USB Type-C cable.

> [!IMPORTANT]
> Make sure all cables are properly connected before proceeding with device discovery.

---

## Initial Setup

### Step 1 — Open the KVM Web Interface

Open the following URL in your laptop's browser:

**https://linkr.now/**

When prompted, click **Allow** to grant local network access.

<p align="center">
  <img src="https://github.com/user-attachments/assets/fc59c788-d7e3-4e45-85df-674c9c735ef4" alt="Allow local network access" width="750">
</p>

---

### Step 2 — Discover Your Radxa Device

Once access is granted, the web interface should automatically scan for connected devices.

1. Wait for the device scan to complete.
2. Locate your Radxa device in the list.
3. Select the device to continue.

<p align="center">
  <img src="https://github.com/user-attachments/assets/baebe569-8f24-42b1-bbcb-6b2d31cc675e" alt="Radxa device discovery" width="750">
</p>

---

### Step 3 — Configure Your Device

After selecting the device, configure the initial access credentials.

| Setting | Description |
| :--- | :--- |
| **Device Name** | Friendly name for your Radxa KVM |
| **Username** | Username used to access the interface |
| **Password** | Secure password for authentication |

Click **Next** to complete the configuration.

<p align="center">
  <img src="https://github.com/user-attachments/assets/e850afea-2d17-47f4-9d9b-a876ac39c91f" alt="Configure Radxa KVM credentials" width="650">
</p>

> [!TIP]
> Use a descriptive device name such as `GEM10-Homelab-KVM` to make it easier to identify.

---

### Step 4 — Log In

Log in using the username and password configured in the previous step.

<p align="center">
  <img src="https://github.com/user-attachments/assets/9bb6bb03-0440-49bd-99ed-5442be6bce0e" alt="Radxa KVM login screen" width="550">
</p>

---

## Step 5 - Wifi 

TODO with a screenshot

---

## Step 6 - Disconnect from laptop and connect to an independent power source

TODO with screenshots

---

## Access Your GEM10 Console

After successful authentication, you should be able to access the **GEM10 server console**.

You can now interact with your server using the keyboard and mouse connected to your laptop.

<p align="center">
  <img src="https://github.com/user-attachments/assets/f8a0712a-6942-4732-8a2b-114f07c553bd" alt="GEM10 server remote console" width="850">
</p>

> [!NOTE]
> The KVM console provides direct access to the server's video output and keyboard/mouse controls, which can be useful for troubleshooting and system administration.

---

## Summary

With **Radxa KVM**, my GEM10 Homelab server can be managed through a browser-based console without needing a dedicated monitor, keyboard, or mouse.

This provides a convenient way to access the server during setup, maintenance, and troubleshooting.
