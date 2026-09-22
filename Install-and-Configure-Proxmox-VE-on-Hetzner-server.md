This page explains how to install and configure Proxmox VE on Hetzner server

## Reference Document

I followed the steps in the official Hetzner documentation: https://community.hetzner.com/tutorials/install-and-configure-proxmox_ve?title=Proxmox_VE/en

## Prerequisites 
- Dedicated server on Hetzner https://www.hetzner.com/sb/

## Steps
- Login to robot.hetzner.com/server

<img width="1909" height="737" alt="image" src="https://github.com/user-attachments/assets/ee2fbf3e-12ee-48e8-9bf0-a4325fa748fb" />

- In the server page click on your running server

<img width="1909" height="737" alt="image" src="https://github.com/user-attachments/assets/2a998f52-c5a4-4e3b-9cf8-72dbe3b234c9" />

- Click on `Rescue`, Choose OS `Linux`, then click on `Activate Rescue System`

<img width="1637" height="852" alt="image" src="https://github.com/user-attachments/assets/d673bf77-66b5-44ca-970b-f20ee92db1d8" />

- Wait for the server to boot and access the server in rescue mode using the root password provided

<img width="926" height="357" alt="image" src="https://github.com/user-attachments/assets/0cdf02e5-acd8-494c-accb-37ce6a535e45" />

- On your laptop run the command:

```
$ ssh -N -o ExitOnForwardFailure=yes -L 127.0.0.1:5901:127.0.0.1:5900 root@162.55.94.253
```

- In a different terminal SSH to the server and then run the command

```
root@rescue ~ # ISO=$(wget -qO- https://enterprise.proxmox.com/iso/ | grep -oE 'proxmox-ve_[0-9.-]+\.iso' | sort -V | tail -n1) && wget "https://enterprise.proxmox.com/iso/$ISO"
--2026-09-22 13:08:51--  https://enterprise.proxmox.com/iso/proxmox-ve_9.2-1.iso
Resolving enterprise.proxmox.com (enterprise.proxmox.com)... 2a0b:7140:5:100::167, 185.219.221.167
Connecting to enterprise.proxmox.com (enterprise.proxmox.com)|2a0b:7140:5:100::167|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 1706178560 (1.6G) [application/octet-stream]
Saving to: ‘proxmox-ve_9.2-1.iso’

proxmox-ve_9.2-1.iso                                                100%[===================================================================================================================================================================>]   1.59G  61.9MB/s    in 31s

2026-09-22 13:09:22 (52.7 MB/s) - ‘proxmox-ve_9.2-1.iso’ saved [1706178560/1706178560]
```

- Run the following command

```
root@rescue ~ # MYMAC=$(ip --json a show up | jq -r 'del(.[] | select(.ifname == "lo")) | .[0].address') && qemu-system-x86_64 \
  -enable-kvm \
  -cpu host \
  -m 16G \
  -boot d \
  -cdrom ./$ISO \
  -drive file=/dev/nvme0n1,format=raw,if=virtio \
  -drive file=/dev/nvme1n1,format=raw,if=virtio \
  -nic none \
  -netdev user,id=n0 \
  -device virtio-net-pci,netdev=n0,mac="$MYMAC" \
  -bios /usr/share/OVMF/OVMF_CODE.fd \
  -vnc 127.0.0.1:0
```

- Using a VNC client connect to localhost and port 5901and you should be able to see the proxmox ve installer

<img width="1024" height="761" alt="image" src="https://github.com/user-attachments/assets/442cb350-0d23-4186-9d61-e03b83a8839a" />

- Choose `Install Proxmox ve (Graphical)`

<img width="1029" height="761" alt="image" src="https://github.com/user-attachments/assets/7c22b2aa-0d75-402d-98d8-8f829b29440f" />

- Click on `I agree`

<img width="1281" height="796" alt="image" src="https://github.com/user-attachments/assets/caf57a22-b063-4fe0-9183-4b4425c6b3a3" />

- Choose the target harddisk `/dev/vda`, then click Next

<img width="1281" height="795" alt="image" src="https://github.com/user-attachments/assets/4621c03d-bacf-4ae7-9451-533bb0b51791" />

- Select the country and timezone and keyboard layout

<img width="1281" height="802" alt="image" src="https://github.com/user-attachments/assets/90446b2a-765b-4e99-8765-65c5fbd4dc63" />

- Set the password

<img width="1276" height="800" alt="image" src="https://github.com/user-attachments/assets/19584c8b-87dd-421f-abfd-c12f2a52f2a0" />

- Set the FQDN 

<img width="1282" height="798" alt="image" src="https://github.com/user-attachments/assets/9153b8ed-46d7-496a-a64b-b5709ee49974" />

- Click `Install`

<img width="1285" height="800" alt="image" src="https://github.com/user-attachments/assets/0f9b3acc-76a6-41f9-846c-37171a4e2530" />

- Once the install finishes, the server will reboot and proxmox should be accessible

<img width="1275" height="796" alt="image" src="https://github.com/user-attachments/assets/55e384b9-0daa-448d-a864-e7bb83e47457" />





