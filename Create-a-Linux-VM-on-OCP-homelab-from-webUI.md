Ref: https://www.redhat.com/en/blog/creating-a-vm-using-the-openshift-web-console

This page explains how to create a virtual machine in Red Hat Openshift.

## Steps:
1- Login to your Openshift Cluster

2- Click on `Workload` -> `Virtualization` -> `VirtualMachines`

<img width="366" height="923" alt="image" src="https://github.com/user-attachments/assets/ac718d52-85fa-476a-a29e-195dbd6ee696" />

3- Click on `Create`

<img width="1370" height="555" alt="image" src="https://github.com/user-attachments/assets/7d633d0f-937a-4bb2-b668-b93cd923dac3" />

4- Choose `custom configuration` and set the VM name then click `Next`

<img width="887" height="888" alt="image" src="https://github.com/user-attachments/assets/a01469d7-9402-45e4-8574-883694f7fa1d" />

5- Choose the OS `RHEL` and the guest operating system type `rhel.10`

<img width="935" height="910" alt="image" src="https://github.com/user-attachments/assets/95863b3e-7b3b-4cd9-9806-a8167c08dca8" />

6- Click on `Add volume`

<img width="1364" height="610" alt="image" src="https://github.com/user-attachments/assets/3ecdd4e6-7629-48bb-8316-804d22436e4a" />

7- Set `Source type` to volume and volume name `rhel-iso` and upload the iso imagethen click `save`

<img width="1112" height="1870" alt="image" src="https://github.com/user-attachments/assets/c0483246-d58e-4d0d-a35d-35b320ebaf42" />

8- Click `Next`

<img width="1244" height="913" alt="image" src="https://github.com/user-attachments/assets/099ef943-0fae-4419-af61-4513273dfc2f" />

9- Choose `General Purpose` and `small: 1cpu, 2Gib`, then click `Next

<img width="1222" height="872" alt="image" src="https://github.com/user-attachments/assets/b35a226f-18c2-4c53-b476-90dab2cba6a1" />

10- Click `Next`

<img width="1268" height="921" alt="image" src="https://github.com/user-attachments/assets/f9a3919b-b887-4e27-8a53-713c2da71774" />

11- Click `Create Virtual Machine`

<img width="1176" height="866" alt="image" src="https://github.com/user-attachments/assets/7451b450-c431-4ba8-aec1-58d16a9f10be" />

12- Machine should start and access from console

<img width="1622" height="1017" alt="image" src="https://github.com/user-attachments/assets/0eb87e7b-71e0-427f-921a-5ea2cced2e4e" />




