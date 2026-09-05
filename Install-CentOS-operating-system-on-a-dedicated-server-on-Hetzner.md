This page describe the installation steps of a dedicated server on robot.hetzner.com/server

The installation will be CentOS

This document is the first step of installing Openshift cluster

## Attribution

This documentation was created based on the steps and guidance provided in the original document by Amedeos. I followed and adapted the documented steps to create this version for my own use.

**Original Document link:** [Install an OpenShift lab on a single Hetzner server with the Assisted Installer](https://amedeos.github.io/openshift/2026/06/29/Install-OpenShift-Assisted-Installer-lab-on-Hetzner.html)

## Steps
1- Login to robot.hetzner.com/server with your account

2- Select your auctioned server

3- Click on `Activate rescue system`

<img width="1325" height="684" alt="image" src="https://github.com/user-attachments/assets/8a445536-847a-4b0f-8c20-7633fa1d9356" />

4- Copy the root password generated

5- Click on `Reset`

<img width="1345" height="609" alt="image" src="https://github.com/user-attachments/assets/06bda570-2bd3-4d00-a281-93260abe47c5" />

6- Select `Execute an automatic hardware reset` then click `Send`

<img width="1345" height="609" alt="image" src="https://github.com/user-attachments/assets/9925cba0-4cd0-4666-9696-5d97fab8c80a" />

7- Wait for the server to come back up in rescue mode.

8- Copy the public IP address

<img width="2337" height="389" alt="image" src="https://github.com/user-attachments/assets/c45b521b-e898-46c1-9411-e143f44e0522" />

9- Open a terminal

10- SSH to the server

```bash
$ ssh root@162.55.94.253
The authenticity of host '162.55.94.253 (162.55.94.253)' can't be established.
ED25519 key fingerprint is: SHA256:ZIETbxsAATdi+qmJB1vNEV2MPQg/L5HGmnlWm3JNWnU
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '162.55.94.253' (ED25519) to the list of known hosts.
root@162.55.94.253's password:
Linux rescue 6.12.67 #1 SMP Fri Jan 23 15:08:53 UTC 2026 x86_64

-------------------------------------------------------------------------------------------------------------------------

  Welcome to the Hetzner Rescue System.

  This Rescue System is based on Debian GNU/Linux 12 (bookworm) with a custom kernel.
  You can install software like you would in a normal system.

  To install a new operating system from one of our prebuilt images, run 'installimage' and follow the instructions.

  Important note: Any data that was not written to the disks will be lost during a reboot.

  For additional information, check the following resources:
    Rescue System:           https://docs.hetzner.com/robot/dedicated-server/troubleshooting/hetzner-rescue-system
    Installimage:            https://docs.hetzner.com/robot/dedicated-server/operating-systems/installimage
    Install custom software: https://docs.hetzner.com/robot/dedicated-server/operating-systems/installing-custom-images
    other articles:          https://docs.hetzner.com/robot

-------------------------------------------------------------------------------------------------------------------------

Rescue System (via Legacy/CSM) up since 2026-09-05 12:33 +02:00

Hardware data:

   CPU1: Intel(R) Core(TM) i7-8700 CPU @ 3.20GHz (Cores 12)
   Memory:  128729 MB (Non-ECC)
   Disk /dev/nvme0n1: 1024 GB (=> 953 GiB) doesn't contain a valid partition table
   Disk /dev/nvme1n1: 1024 GB (=> 953 GiB) doesn't contain a valid partition table
   Total capacity 1907 GiB with 2 Disks

Network data:
   eth0  LINK: yes
         MAC:  f0:2f:74:82:27:12
         IP:   162.55.94.253
         IPv6: 2a01:4f8:271:2786::2/64
         Intel(R) PRO/1000 Network Driver

root@rescue ~ #
```

11- Wipe the start of the disk (this clears any previous partition table – destructive, make sure you are on the right machine)

```bash
$ dd if=/dev/zero bs=1M count=10240 oflag=direct status=progress of=/dev/nvme0n1
```

12- Launch `installimage`

```
$ installimage
```

13- Select `CentOS Stream`

<img width="1123" height="743" alt="image" src="https://github.com/user-attachments/assets/64b7dc20-a81f-4047-91d3-faacf8c39c31" />

14- Pick the latest CentOS Stream base image `CentOS-1000-stream-amd64-base`

<img width="489" height="315" alt="image" src="https://github.com/user-attachments/assets/3f138bf5-2bd8-4a4a-85b3-8d1d966a339d" />

15- `installimage` will now open an editor on the configuration file

<img width="642" height="364" alt="image" src="https://github.com/user-attachments/assets/ed8c003d-2097-43e1-97dc-60a4c00a67d6" />

16- Set the hostname as `ocp-lab`

<img width="272" height="170" alt="image" src="https://github.com/user-attachments/assets/8002c828-7740-474c-aaa5-53220fd5b828" />

17- Set the partition ( I configured 16G for swap and 2G for boot and the rest for the OS)

<img width="204" height="82" alt="image" src="https://github.com/user-attachments/assets/62e50824-7abe-44bf-97a3-49a5cf35222f" />

18- Save and close the editor (F10, then confirm):

<img width="497" height="201" alt="image" src="https://github.com/user-attachments/assets/1bef087c-3b8f-4269-b88d-f78df8712c61" />

19- Confirm that the data on the disk will be wiped out

<img width="483" height="237" alt="image" src="https://github.com/user-attachments/assets/1453adb5-b14c-4cdb-ad59-58dac60c25ab" />

20- Wait for the installation to finish

<img width="535" height="369" alt="image" src="https://github.com/user-attachments/assets/1b5a7ed5-f70b-4a08-8a8f-3f576a11229b" />

21- Once the installation completes reboot the server

<img width="498" height="723" alt="image" src="https://github.com/user-attachments/assets/77f7d626-39dc-4a2d-a671-cea5c4bdf51e" />


