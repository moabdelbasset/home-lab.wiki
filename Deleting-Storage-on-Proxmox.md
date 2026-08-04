This page explains how to delete configured storage on Proxmox

Prerequisites:
- Migrate/Delete the data on the storage to be ready for deletion.

Steps:
- Login to `https://pve.aymantech.net:8006`

- Click on `Storage`

<img width="500" height="341" alt="image" src="https://github.com/user-attachments/assets/5495f37e-e3b6-4e4b-80c7-85ea7e5a8dad" />

- Select the storage you want to delete

<img width="1907" height="329" alt="image" src="https://github.com/user-attachments/assets/baa18d7c-cfa6-4a60-b2a1-ee018eab9b83" />

- Click `Remove`

<img width="1907" height="329" alt="image" src="https://github.com/user-attachments/assets/22432dd7-7bfb-41a5-be07-e16892310211" />

- Click `Yes`

<img width="444" height="167" alt="image" src="https://github.com/user-attachments/assets/28a6a108-01bf-4016-86cb-85e4fd02e4b9" />

- Open an SSH Terminal for pve and run the following commands:

```
$ lvremove /dev/external4tb/external4tb
Do you really want to remove active logical volume external4tb/external4tb? [y/n]: y
  Logical volume "external4tb" successfully removed.
$ vgremove external4tb
```

- Click on `pve`

<img width="313" height="402" alt="image" src="https://github.com/user-attachments/assets/dccddc64-02bb-4148-afde-b55b83fff215" />

- Click on `Disks`

<img width="461" height="723" alt="image" src="https://github.com/user-attachments/assets/7b3daf6d-1ceb-4fc0-8582-1e5eb8869fe3" />

- Select the disk you want to wipe out

<img width="1006" height="393" alt="image" src="https://github.com/user-attachments/assets/b2ff7700-5324-4e5b-bda6-cb1bf8cd25a2" />

- Click on `Wipe Disk`

<img width="1006" height="393" alt="image" src="https://github.com/user-attachments/assets/e673f252-1115-4ecc-8cec-c04b4f7f3843" />

- Click `Yes`

<img width="471" height="296" alt="image" src="https://github.com/user-attachments/assets/ec46d7fc-1fb1-4bda-b0ab-5046370db7fb" />



