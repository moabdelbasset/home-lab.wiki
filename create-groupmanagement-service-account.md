# Create Group Management Service Account on Windows Server 2016

## steps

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

- type `powershell`

<img width="955" height="803" alt="image" src="https://github.com/user-attachments/assets/7307a9eb-f0c8-40be-860f-a9275fed8440" />

---

- select `Windows PowerShell`

<img width="955" height="803" alt="image" src="https://github.com/user-attachments/assets/2ce88910-40aa-45c9-b6a1-33cc72bf7ae1" />

---

- Run the following command

```
Add-kdsRootkey -EffectiveTime ((get-date).AddHours(-10))
```

<img width="855" height="304" alt="image" src="https://github.com/user-attachments/assets/e732345e-7706-409c-8a19-5be6b1eb374c" />

