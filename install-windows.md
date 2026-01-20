# Install Windows 2016

## Prerequisites
- create a windows vm

## steps
- open a browser  
- go to Proxmox VE  
  `https://pve.aymantech.net:8006/`  
- login with your root account  

  <img src="https://github.com/user-attachments/assets/cb23007a-d609-46e4-946c-ec7b33e62bf6" width="800"/>

---
- select the VM you created and click start VM
<img width="1726" height="563" alt="image" src="https://github.com/user-attachments/assets/4eb9350b-2d11-4ba0-82d7-b2998c4efa2c" />

---

- click on open console

---

- from the console you the vm should boot from the iso and you will see the installation menu, click next
<img width="1278" height="875" alt="image" src="https://github.com/user-attachments/assets/f4a7834c-1610-49cf-b9f9-ac5b135322eb" />

---

- click on install now
<img width="654" height="486" alt="image" src="https://github.com/user-attachments/assets/2eb2d487-6f60-4289-a8a8-d93612abf2e9" />

---

- click on I don't have product key
<img width="698" height="533" alt="image" src="https://github.com/user-attachments/assets/c3731142-d219-48fc-bf5c-4683964ee823" />
---

- select `Windows Server 2016 Standard Edition (Desktop Experience)`
<img width="679" height="520" alt="image" src="https://github.com/user-attachments/assets/d31567cb-8711-4423-a318-09e0e9789d2b" />
---

- click on the checkbox
<img width="663" height="501" alt="image" src="https://github.com/user-attachments/assets/f8b1b9c9-8be9-4a8d-8599-63f7f2a02eb4" />
---

- click on `Install Windows only`
<img width="671" height="500" alt="image" src="https://github.com/user-attachments/assets/8da84e76-e114-40f8-bff0-5171f9f45f9b" />

---
- click on `load drivers`
<img width="686" height="509" alt="image" src="https://github.com/user-attachments/assets/22abf8ca-df01-491d-9040-4caa2b3cfa71" />
---
- select the location of the virtio driver, then click next
<img width="639" height="481" alt="image" src="https://github.com/user-attachments/assets/609e5405-da76-4e0c-b39e-78096dbbab6a" />

---

- once the driver is installed you should see the installation disk, click next
<img width="744" height="560" alt="image" src="https://github.com/user-attachments/assets/83afa24d-2b57-4a34-94d1-fd19dcf57478" />
---

- wait until the installation completes and the vm will reboot
---

- after reboot, set the administrator password, then click finish
<img width="743" height="424" alt="image" src="https://github.com/user-attachments/assets/2e65681b-d8ae-4364-8656-04692418cbdd" />

---
- test login with your admin account
<img width="969" height="582" alt="image" src="https://github.com/user-attachments/assets/2cb040ec-325f-46a4-8154-252169040f95" />



