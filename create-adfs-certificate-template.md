# Create ADFS Certificate Template

This document explains the steps of configure a certificate template for the ADFS

## Prerequistes
- Windows 2016 installed
- Certificate Authority role is installed and configured

## Steps

- open a browser  
- go to Proxmox VE  
  `https://pve.aymantech.net:8006/`  
- login with your root account  

  <img src="https://github.com/user-attachments/assets/cb23007a-d609-46e4-946c-ec7b33e62bf6" width="800"/>

---
- select the VM you created and click console

<img width="1726" height="563" alt="image" src="https://github.com/user-attachments/assets/4eb9350b-2d11-4ba0-82d7-b2998c4efa2c" />

---

- login to your windows vm
<img width="1273" height="830" alt="image" src="https://github.com/user-attachments/assets/b4b9b3b6-e616-4b9d-a5c7-d2d573feedf7" />


---

- click on the start menu

<img width="646" height="678" alt="image" src="https://github.com/user-attachments/assets/b6a44d95-ca13-403c-8b30-1df6bfc689bb" />

---

- type `mmc`

<img width="528" height="702" alt="image" src="https://github.com/user-attachments/assets/9921c753-ec08-4424-b2b4-793e0e0d94d0" />

---

- click `mmc`

<img width="528" height="702" alt="image" src="https://github.com/user-attachments/assets/1fbda7cc-2a8f-4016-8ae9-6e0a8d20eb2e" />

---

- in the mmc tab click on `File` then click on `Add/Remove Snap-in`

<img width="946" height="541" alt="image" src="https://github.com/user-attachments/assets/6d55ec9e-1bbf-4524-9512-95827599c967" />

---

- click on `Certificates`, then click on Add

<img width="678" height="472" alt="image" src="https://github.com/user-attachments/assets/ba5d65bf-a56d-4b2c-b2d1-9618612f709e" />

---

- click on `Computer account` then click `Next`

<img width="682" height="474" alt="image" src="https://github.com/user-attachments/assets/da693a4f-2a32-43af-8f3b-d0c65119d36a" />

---

- click `Finish`

<img width="667" height="477" alt="image" src="https://github.com/user-attachments/assets/f86e87f3-9165-49c3-8f0c-a02a2e76f1d2" />

---

- click ok

<img width="677" height="473" alt="image" src="https://github.com/user-attachments/assets/3520ded3-863c-4869-aceb-8ae2dda5fa15" />

---

- in the mmc tab click on the `Certificates` drop down menu. Right click on `Personal`. Go over `All tasks`. Click on `Request New Certificate`

<img width="942" height="539" alt="image" src="https://github.com/user-attachments/assets/ce4e26fa-4165-4057-a719-d0cd28ca2865" />

---

- click `Next`

<img width="630" height="463" alt="image" src="https://github.com/user-attachments/assets/7169fbf8-3584-451e-aa76-220037303dbd" />

---

- click Next

<img width="630" height="458" alt="image" src="https://github.com/user-attachments/assets/0f20de60-c73c-43c9-b61d-06272f26b5f0" />

---

- select the ADFS server check box and click on the blue link

<img width="634" height="452" alt="image" src="https://github.com/user-attachments/assets/f2ebebe3-de68-46b5-a67f-21d81f3ac172" />

---

- type the hostname of the adfs server `windows.aymantech.net`

<img width="504" height="507" alt="image" src="https://github.com/user-attachments/assets/9dfac16f-e25f-4fa8-b25e-9e33cc7762aa" />

---

- click add

<img width="504" height="507" alt="image" src="https://github.com/user-attachments/assets/fd8b1469-cf7b-4c7d-865d-2c1b34e67f80" />

---

- in the alternative name section select the type DNS then set the value to `windows.aymantech.net` then click add

<img width="507" height="514" alt="image" src="https://github.com/user-attachments/assets/ee56e66f-4458-4303-9347-e03e246de127" />

---

- in the alternative name section select the type DNS then set the value to `certauth.windows.aymantech.net` then click add

<img width="501" height="502" alt="image" src="https://github.com/user-attachments/assets/b1022e19-89e7-47a4-9458-ce0f24ef7270" />

---

- go to general tab and type a friendly name `ADFS Certificate`

<img width="510" height="509" alt="image" src="https://github.com/user-attachments/assets/5bedacf1-e007-4635-8907-c44df3ff700f" />

---

- go to private key tab and select the key option drop down menu and click on the `Make private key exportable`

<img width="500" height="504" alt="image" src="https://github.com/user-attachments/assets/afc3af4d-b411-4dc7-ac29-8ad1420217a2" />.

---

- click ok

<img width="511" height="510" alt="image" src="https://github.com/user-attachments/assets/59a9c64e-1c99-41d6-87da-b77f6a6daf57" />

---

- select the ADFS server and click Enroll

<img width="635" height="452" alt="image" src="https://github.com/user-attachments/assets/e33d337a-f6a4-4ea3-a5a0-d517b6934674" />

---

- click on finish

<img width="629" height="455" alt="image" src="https://github.com/user-attachments/assets/dd7587e7-f3fb-4c05-95e0-bcf3b5428d99" />

