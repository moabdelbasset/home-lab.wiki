# Guide: Installing and Configuring Certification Authority (AD CS)

This documentation explains the steps of setting up a Root Certification Authority on Windows Server 2016 

## Prerequistes
- Windows 2016 server installed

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

- click on the start menu and click on the server manager

<img width="634" height="669" alt="image" src="https://github.com/user-attachments/assets/9c5a375b-e570-4076-a770-9a7cdd896ac1" />


---

- click add roles and features

<img width="591" height="326" alt="image" src="https://github.com/user-attachments/assets/48a2b1c9-0a6d-4d2b-83d8-05d414ef89c2" />

---

- click next

<img width="792" height="564" alt="image" src="https://github.com/user-attachments/assets/a9df4c79-bdc8-4b3a-a6bc-d417379679db" />

---

- click next

<img width="785" height="558" alt="image" src="https://github.com/user-attachments/assets/41aa3d99-a6c9-49af-a539-6bad12f02be4" />

---

- click on select server from the server pool, then click next

<img width="788" height="557" alt="image" src="https://github.com/user-attachments/assets/a6bee9cd-51c5-45a3-b967-0070ecf9d406" />

---

- click on `Active Directory Certificate Services`

<img width="784" height="560" alt="image" src="https://github.com/user-attachments/assets/a4c35b20-ccaa-40d8-8ecc-07dd8c90540b" />

---

- click on `Add Features`

<img width="788" height="557" alt="image" src="https://github.com/user-attachments/assets/cd8cf5ef-246b-4e83-b906-4fd040f08e99" />

---

- click `Next`

<img width="790" height="558" alt="image" src="https://github.com/user-attachments/assets/1fa05a34-80d6-40de-8155-f06b8f97d4b5" />

---

- click `Next`

<img width="785" height="561" alt="image" src="https://github.com/user-attachments/assets/0bba670a-0d49-4d7f-802c-88e51409cea4" />

---

- click `Next`

<img width="789" height="561" alt="image" src="https://github.com/user-attachments/assets/93fc0082-4c88-45e3-b784-753235c33fb5" />

---

- click `Next`

<img width="784" height="562" alt="image" src="https://github.com/user-attachments/assets/3772a760-f877-4d55-99f8-ef2137b47c28" />

---

- click `Install`

<img width="795" height="559" alt="image" src="https://github.com/user-attachments/assets/a2fe64ff-f797-458d-95c6-7b36d7320e9a" />

---

- once the installation finishes click `Close`

<img width="786" height="561" alt="image" src="https://github.com/user-attachments/assets/839e91cf-aca9-444f-935a-309740dfe27f" />

---

- in the server manager tab, click on the flag icon on top right

<img width="1270" height="747" alt="image" src="https://github.com/user-attachments/assets/c4e95f91-9f2c-4da5-bb0e-31c59f8110d5" />

---

- click on the `Post-deployment Configuration`

<img width="1281" height="757" alt="image" src="https://github.com/user-attachments/assets/1d7ca549-0e52-4931-b3ca-5c016118cfca" />

---

- click `Next`

<img width="762" height="554" alt="image" src="https://github.com/user-attachments/assets/551fc65f-2470-4528-9e33-ad001c16082f" />

---

- click on the `Certificate Authority` check box then click `Next`

<img width="774" height="564" alt="image" src="https://github.com/user-attachments/assets/88865caa-4802-4154-b42c-53162865441a" />

---

- leave the default settings and click `Next`

<img width="765" height="560" alt="image" src="https://github.com/user-attachments/assets/0321a8b4-3a51-49ba-ad51-b0ce1caf1310" />

---

- leave the default settings and click `Next`

<img width="756" height="558" alt="image" src="https://github.com/user-attachments/assets/900c39fd-5c02-461f-843d-4b3e17e6908a" />

---

- leave the default settings and click `Next`

<img width="760" height="554" alt="image" src="https://github.com/user-attachments/assets/ba26bb75-ada0-4afb-9079-b4f87d9c51f9" />

---

- leave the default settings and click `Next`

<img width="758" height="557" alt="image" src="https://github.com/user-attachments/assets/6b972465-d16c-4c20-af84-d2ab826347c6" />

---

- leave the default settings and click `Next`

<img width="763" height="560" alt="image" src="https://github.com/user-attachments/assets/aa602fa3-7f5c-4233-b7ca-9bf10bb0afcc" />

---

- leave the default settings and click `Next`

<img width="763" height="557" alt="image" src="https://github.com/user-attachments/assets/d9255f03-6cd2-4ec2-8ad3-ea90d9424637" />

---

- leave the default settings and click `Next`

<img width="762" height="564" alt="image" src="https://github.com/user-attachments/assets/79773755-b91e-4032-9e39-d71f7822a347" />

---

- click on `Configure`

<img width="760" height="555" alt="image" src="https://github.com/user-attachments/assets/91ad24e7-45c4-43bf-8c8b-516cebbc99ea" />

---

- once the configuration finishes click `Close`

<img width="763" height="564" alt="image" src="https://github.com/user-attachments/assets/5723a09d-a74e-4757-a993-503d958e356d" />

