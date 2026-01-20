# Installing and Configuring Active Directory (Windows Server 2016)

This document outlines the standard procedure for deploying Active Directory Domain Services (AD DS) using the Server Manager GUI.

---

## 1. Prerequisites
Before starting the installation, it is recommended to complete these two steps to prevent future configuration errors:

* **Set a Static IP Address:** Ensure the server has a fixed IP to maintain DNS stability.
* **Rename the Server:** Change the server name to a standard naming convention (e.g., `windows`) before promotion.

---

## 2. Installation Steps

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

<img width="797" height="556" alt="image" src="https://github.com/user-attachments/assets/5fc0b9d5-403d-42cb-ab06-37dbab2ca839" />


---

- click next

<img width="784" height="558" alt="image" src="https://github.com/user-attachments/assets/579540c2-7660-40e3-80c8-89a052503662" />

---

- click next

<img width="793" height="565" alt="image" src="https://github.com/user-attachments/assets/2657932d-2502-44d5-b5c1-e3833aa228f8" />

---

- select AD DS

<img width="796" height="559" alt="image" src="https://github.com/user-attachments/assets/97eee874-df03-46b1-8476-e9970cf2155c" />

---

- click on add features

<img width="420" height="425" alt="image" src="https://github.com/user-attachments/assets/fa03d2cc-2deb-410f-8f2d-57743b86cecf" />

---

- click next

<img width="789" height="562" alt="image" src="https://github.com/user-attachments/assets/a2e390e3-84ab-4dcd-b6ac-d37c0947058a" />

---

- click next

<img width="797" height="565" alt="image" src="https://github.com/user-attachments/assets/42a86bb4-8a38-40d4-87ae-4d721a8f014d" />

---

- click next

<img width="790" height="561" alt="image" src="https://github.com/user-attachments/assets/2fffc88e-6293-4f32-8cd3-dc936c5d0781" />

---

- click install

<img width="792" height="565" alt="image" src="https://github.com/user-attachments/assets/35fdf5f3-1afb-4ded-9121-0359790edb05" />

---

## 3. Configuration Steps

- once the installation completes, in the server manager tab click on the flag icon on top right screen

<img width="1277" height="758" alt="image" src="https://github.com/user-attachments/assets/38947a78-4236-4c9d-9c63-f474320f0799" />

---

- click on promote this server to a domain controller

<img width="398" height="344" alt="image" src="https://github.com/user-attachments/assets/713e2a44-64ab-480d-b615-4add6d6e648c" />

---

- select a new forest and add the domain name aymantech.net, then click next

<img width="770" height="562" alt="image" src="https://github.com/user-attachments/assets/fc295c89-3b0c-449f-be83-9140f27486a6" />


---

- set the password, then click next

<img width="761" height="559" alt="image" src="https://github.com/user-attachments/assets/9310de74-b753-42d8-a61c-b38ce9a2fd56" />

---

- click next

<img width="768" height="558" alt="image" src="https://github.com/user-attachments/assets/db2cb6a8-9320-498c-8a38-9ca3ba87ac55" />

---

- click next

<img width="766" height="559" alt="image" src="https://github.com/user-attachments/assets/b4c11db5-b072-48dc-ad98-4d84070c868b" />

---

- click next

<img width="762" height="563" alt="image" src="https://github.com/user-attachments/assets/92cee5c5-291e-4772-8a69-7833ed6dcec9" />


---

- click install

<img width="759" height="560" alt="image" src="https://github.com/user-attachments/assets/cd200093-138f-4f20-a34b-2c035ab94720" />



