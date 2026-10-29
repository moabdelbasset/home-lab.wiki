# Single Node OpenShift installation in Homelab server

This guide documents replacing Proxmox on the physical home server with Single Node OpenShift (SNO), then using OpenShift Virtualization to run practice VMs.

| Item | Lab value |
|---|---|
| CPU | AMD Ryzen 7 6800H, 8 cores / 16 threads, AMD-V |
| Memory | Approximately 32 GB installed; Linux reports approximately 30 GiB |
| Cluster name | `ocp-homelab` |
| Base domain | `aymantech.net` |
| Cluster domain | `ocp-homelab.aymantech.net` |
| Node IPv4 address | `192.168.178.41` |
| LAN subnet | `192.168.178.0/24` |
| Wired NIC MAC | `c8:ff:bf:00:77:82` |
| Previous Proxmox physical NIC | `enp2s0`; identify by MAC after boot |
| DNS resolvers | `1.1.1.1`, `1.0.0.1`, subject to resolution checks below

## Steps 

1- Login to `console.redhat.com`

2- Go to `Fleet Management` then `Clusters`, click on `Create Cluster`

<img width="1395" height="1032" alt="image" src="https://github.com/user-attachments/assets/29beb6bb-a3ab-4792-9cf5-3922cdc74b3e" />

3- Choose the `Assisted installer` option and click on `Create Cluster`

<img width="470" height="867" alt="image" src="https://github.com/user-attachments/assets/aaeae665-5ccd-445e-afaf-eaf5882034d1" />

4- Set the following information, then click next

```
Cluster name: ocp-homelab
Base domain: aymantech.net
Openshift version: 4.22.18
CPU arch: x86_64
Number of control plane nodes: 1 single node
Host's network configuration: Static IP, bridges and bonds
```
<img width="729" height="882" alt="image" src="https://github.com/user-attachments/assets/ccff37f4-a97a-4354-a834-96b472a1c3da" />

<img width="371" height="597" alt="image" src="https://github.com/user-attachments/assets/e51cdec3-620d-428d-8917-7856427473a6" />

5- In the network configuration, set the following:

```
Networking stack type:  IPv4
DNS: 1.1.1.1, 1.0.0.1
Subnet: 192.168.178.0/24
Default gateway: 192.168.178.1
```

<img width="878" height="862" alt="image" src="https://github.com/user-attachments/assets/779cd72b-f9ed-48b3-a6ae-a59e94bc4865" />


6- In the static network configuration set the mac address of teh server and the IP address

<img width="693" height="738" alt="image" src="https://github.com/user-attachments/assets/8f26fe04-0aef-4a29-9798-123d652d9a95" />

7- Don't choose the operators for now will be installed later

<img width="1212" height="653" alt="image" src="https://github.com/user-attachments/assets/791ae0f4-f0f3-4c89-85a4-d5757b902857" />

8- Click on `Add host`

<img width="1181" height="862" alt="image" src="https://github.com/user-attachments/assets/ffc8409d-63ef-4834-a848-c7a1746fc4b3" />

9- Choose the provisioning type as `Full image` and upload your SSH key, then click on Generate ISO

<img width="569" height="837" alt="image" src="https://github.com/user-attachments/assets/fe038ee8-d428-4d19-bd86-447100baa8ab" />

10- Download the ISO using the provided command

<img width="563" height="711" alt="image" src="https://github.com/user-attachments/assets/5c632a63-0fc4-4643-962c-46e13426e0c9" />

11- Use BalenaEtcher to write the iso on a bootable flash disk

<img width="808" height="495" alt="image" src="https://github.com/user-attachments/assets/2bb7f7d3-bf53-4a73-916f-646d1ffbb8ea" />

12- Attach the bootable flash to the server and boot from it

13- Once the server boot from flash you should see the host is discovered and ready, click Next

<img width="1527" height="688" alt="image" src="https://github.com/user-attachments/assets/b54ba5a6-5f2c-4c6c-98cc-05d8c399defa" />

14- Choose the installation disk, then click next

<img width="1198" height="788" alt="image" src="https://github.com/user-attachments/assets/76d9f6b9-067e-4917-9900-e4da63f42d88" />

15- Review the configuration and then click next

<img width="1227" height="915" alt="image" src="https://github.com/user-attachments/assets/28f47136-e786-4a77-acd6-09d9b836f049" />

16- In the custom manifests, click next

<img width="1255" height="848" alt="image" src="https://github.com/user-attachments/assets/e1b5c67e-b3aa-44ef-874f-523c03b1b66a" />

17- Installation will start

<img width="1155" height="875" alt="image" src="https://github.com/user-attachments/assets/0f8b9cc0-8d91-401b-9a1e-a2c0406671de" />

18- During the installation you will need to reboot the server and boot from the installed disk

<img width="948" height="382" alt="image" src="https://github.com/user-attachments/assets/66584266-7e7e-4859-8fbe-c9782f84467d" />

19- After the reboot the installation continues

<img width="1436" height="716" alt="image" src="https://github.com/user-attachments/assets/37d7d42e-14b2-495a-ad3f-05f1df8fe28f" />

20- Installation completes

<img width="942" height="860" alt="image" src="https://github.com/user-attachments/assets/552091ce-d696-4e9c-ad08-467ea4f554e0" />

21- Make sure to add the following entries in the cloud flare DNS to map to IP 192.168.178.41

```
api.ocp-homelab
api-int.ocp-homelab
*.apps.ocp-homelab
```

22- Access the cluster

<img width="1893" height="1047" alt="image" src="https://github.com/user-attachments/assets/112c024f-98a7-4fde-b36a-178a54dc9249" />

23- Go to `EcoSystem` -> `Software Catalog`

<img width="1418" height="823" alt="image" src="https://github.com/user-attachments/assets/a5f88256-41c9-4f4e-9418-bc1422f6553a" />

24- Search for `LVM Storage, provided by Red Hat`.

<img width="519" height="445" alt="image" src="https://github.com/user-attachments/assets/d549aa06-6ed0-4aea-b939-c26d6b9ae10b" />

25- Click `Install`

<img width="850" height="876" alt="image" src="https://github.com/user-attachments/assets/c0e1d6d7-c002-4730-820b-516db2964ae3" />

<img width="1124" height="870" alt="image" src="https://github.com/user-attachments/assets/b0e498e6-671b-44a9-bcaa-ad4b9192e6a8" />


26- It will ask you to create an LVM Cluster

<img width="1022" height="777" alt="image" src="https://github.com/user-attachments/assets/f54837a8-0ab6-434b-9e4d-e3982667371a" />

27- Select the YAML View and add the following:

```
apiVersion: lvm.topolvm.io/v1alpha1
kind: LVMCluster
metadata:
  name: homelab-lvm
spec:
  storage:
    deviceClasses:
      - name: vg1
        default: true
        fstype: xfs
        deviceSelector:
          paths:
            - /dev/disk/by-id/nvme-Lexar_SSD_NM790_2TB_RCX118R003647P2202
          forceWipeDevicesAndDestroyAllData: false
        thinPoolConfig:
          name: thin-pool
          sizePercent: 90
          overprovisionRatio: 1
```

28- Click `Create`

<img width="1042" height="853" alt="image" src="https://github.com/user-attachments/assets/45c9f280-0e6d-49a9-b167-c7157db0e188" />

29- Once the `lvms-vg1` exists, set it as the default for VM disks

```
$ oc get volumesnapshotclass
NAME       DRIVER       DELETIONPOLICY   AGE
lvms-vg1   topolvm.io   Delete           9m
$ oc annotate storageclass lvms-vg1 \
  storageclass.kubevirt.io/is-default-virt-class="true" \
  --overwrite
storageclass.storage.k8s.io/lvms-vg1 annotated
$ oc annotate volumesnapshotclass lvms-vg1 \
  snapshot.storage.kubernetes.io/is-default-class="true" \
  --overwrite
volumesnapshotclass.snapshot.storage.k8s.io/lvms-vg1 annotated
```

