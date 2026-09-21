This page explains how to install Openshift Cluster on Hetzner server


12- Create the cluster from the console, Go to the [Hybrid Cloud Console](https://console.redhat.com/) and open the OpenShift section

<img width="1207" height="407" alt="image" src="https://github.com/user-attachments/assets/d804a665-fac4-442c-ae7a-18ed1f0a4fce" />

13- Click on `Create cluster with Assisted installer`

<img width="762" height="305" alt="image" src="https://github.com/user-attachments/assets/a9d531b8-9d00-4a9e-8dd7-4c9d09c8fdbd" />

14- Set the cluster name and domain

<img width="573" height="575" alt="image" src="https://github.com/user-attachments/assets/8b728691-d0b4-46f1-a6e6-6834fa2e0cdf" />

15- Keep 3 control plane nodes (a highly-available, compact cluster) and DHCP only for the hosts’ network configuration, then click Next

<img width="586" height="706" alt="image" src="https://github.com/user-attachments/assets/0b3b75f4-21f9-4ca8-9712-b38aeca0e6bc" />

16- On the Operators step you can leave the bundles unselected (we install ODF later from the automation) and continue

<img width="1035" height="500" alt="image" src="https://github.com/user-attachments/assets/31cc7d60-1f66-456d-bbea-a3cf24fee6fc" />

17- On Host discovery, click Add hosts

<img width="904" height="548" alt="image" src="https://github.com/user-attachments/assets/412b8a8a-fc05-4816-90a4-5ec28c2de9b5" />

18- Choose the Full image file provisioning type, paste the SSH public key you created earlier (files/.ssh/id_rsa.pub), and click Generate Discovery ISO

<img width="562" height="749" alt="image" src="https://github.com/user-attachments/assets/4b79ff5b-246f-4c95-b7aa-8bc9b419fc5d" />

19- Copy the wget command to download the ISO. On the Hetzner server, fetch it into the images directory

<img width="562" height="685" alt="image" src="https://github.com/user-attachments/assets/44c62bdb-5dc6-466a-bcb7-dced2b7fa0f8" />

```bash
$ cd ../images/
$ wget -O discovery_image_ocp-lab.iso 'https://api.openshift.com/api/assisted-images/bytoken/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE3ODg3MDM5MjQsInN1YiI6IjdlZWE4OWVjLTI5ZWEtNGI1Zi1iMDJhLTFmZTU3NDhmMTc3ZiJ9.eJ0Kvrj-qIyTf-S3qjxWs3zZW8pICwsff0KOU80mwyc/4.22/x86_64/full.iso'
```

20- Start deploying the lab

```bash
$ cd /root/ocp-assisted-in-the-jars/
$ make deploy
```

**NOTE** the following message appeared

```
TASK [Confirm cluster creation on console.redhat.com] ***********************************************************************************************************************************************************************************************
[Confirm cluster creation on console.redhat.com]
Before proceeding, ensure you have:
  1. Created the cluster on console.redhat.com (Assisted Installer)
  2. Added the SSH public key (/root/ocp-assisted-in-the-jars/playbooks/../files/.ssh/id_rsa.pub) to the cluster configuration
  3. Generated the discovery ISO
  4. Copied the ISO to /var/lib/libvirt/images/discovery-image.iso
Press ENTER to continue or Ctrl+C to abort:
```

You need to do the following in another terminal on the server

```bash
$ cp /root/images/discovery_image_ocp-lab.iso /var/lib/libvirt/images/discovery-image.iso
```

21- The playbook boots the control-plane VMs from the ISO. A short while later, the three hosts register on the console and report Ready – click Next

<img width="1365" height="832" alt="image" src="https://github.com/user-attachments/assets/bf446cd4-0f2d-4556-8ee8-c50abc2ae578" />

22- On Storage, the discovered disks are shown – leave the defaults and click Next (ODF will use external Ceph, not these disks)

<img width="1400" height="663" alt="image" src="https://github.com/user-attachments/assets/2e4ff72e-dcac-4b38-b585-d30db7ab8b09" />

23- On Networking, keep cluster-managed networking, set the API VIP (192.168.203.80) and Ingress VIP (192.168.203.81), then click Next

<img width="674" height="643" alt="image" src="https://github.com/user-attachments/assets/32f87d7f-ec2b-4c25-a279-b63cd770cacf" />

24- Install the cluster

<img width="1010" height="811" alt="image" src="https://github.com/user-attachments/assets/ba833cbc-1a36-41d0-aaf0-a954e5cb5098" />

25- Download the kube config file

<img width="797" height="638" alt="image" src="https://github.com/user-attachments/assets/d8a98d8c-82ed-42c4-846d-229a608732cf" />

26- Once the installation completes, you can access the Openshift console using the username and password

<img width="1462" height="1660" alt="image" src="https://github.com/user-attachments/assets/2c714711-33f1-41e3-8997-f50d90e27dd0" />

<img width="1724" height="958" alt="image" src="https://github.com/user-attachments/assets/1a5ce40f-56a0-4341-806d-108cee60a493" />


**Note** Add these entries to /etc/hosts on the machine where you open the console:

```
<HYPERVISOR_PUBLIC_IP> console-openshift-console.apps.ocp-lab.aymantech.net oauth-openshift.apps.ocp-lab.aymantech.net
<HYPERVISOR_PUBLIC_IP> api.ocp-lab.aymantech.net
```

Later I would use Cloudflare DNS


For the CLI access you can run the following command from your laptop (make sure that you have oc command installed)

```bash
$ export KUBECONFIG=/Users/mohamedayman/Downloads/kubeconfig-noingress
$ oc get nodes
NAME              STATUS   ROLES                         AGE     VERSION
control-plane-0   Ready    control-plane,master,worker   6h19m   v1.35.6
control-plane-1   Ready    control-plane,master,worker   6h36m   v1.35.6
control-plane-2   Ready    control-plane,master,worker   6h36m   v1.35.6
```


