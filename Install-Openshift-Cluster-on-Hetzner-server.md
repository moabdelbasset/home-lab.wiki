This page explains how to install Openshift Cluster on Hetzner server

The installation is done through automation Ansible scripts

## Attribution

This documentation was created based on the steps and guidance provided in the original document by Amedeos. I followed and adapted the documented steps to create this version for my own use.

Original Document link: [Install an OpenShift lab on a single Hetzner server with the Assisted Installer](https://amedeos.github.io/openshift/2026/06/29/Install-OpenShift-Assisted-Installer-lab-on-Hetzner.html)

## Steps

1- Open a terminal

2- SSH to the server

3- Install the required packages

```bash
$ dnf install git
$ dnf install -y epel-release
$ dnf install -y ansible-core
```

4- Run the following commands

```bash
$ tmux
$ git clone https://github.com/amedeos/ocp-assisted-in-the-jars
$ cd ocp-assisted-in-the-jars
```

5- Install the required Ansible collections

```bash
$ make collections
ansible-galaxy collection install -r requirements.yml --force
Starting galaxy collection install process
Process install dependency map
Starting collection install process
Downloading https://galaxy.ansible.com/api/v3/plugin/ansible/content/published/collections/artifacts/community-libvirt-2.3.0.tar.gz to /root/.ansible/tmp/ansible-local-19927f3pnx602/tmp8wl3zz8l/community-libvirt-2.3.0-orlizsg5
Downloading https://galaxy.ansible.com/api/v3/plugin/ansible/content/published/collections/artifacts/ansible-posix-2.2.2.tar.gz to /root/.ansible/tmp/ansible-local-19927f3pnx602/tmp8wl3zz8l/ansible-posix-2.2.2-uo9naja6
Installing 'community.libvirt:2.3.0' to '/root/.ansible/collections/ansible_collections/community/libvirt'
community.libvirt:2.3.0 was installed successfully
Installing 'ansible.posix:2.2.2' to '/root/.ansible/collections/ansible_collections/ansible/posix'
ansible.posix:2.2.2 was installed successfully
Downloading https://galaxy.ansible.com/api/v3/plugin/ansible/content/published/collections/artifacts/community-crypto-3.3.0.tar.gz to /root/.ansible/tmp/ansible-local-19927f3pnx602/tmp8wl3zz8l/community-crypto-3.3.0-wyu0or3c
Installing 'community.crypto:3.3.0' to '/root/.ansible/collections/ansible_collections/community/crypto'
Downloading https://galaxy.ansible.com/api/v3/plugin/ansible/content/published/collections/artifacts/community-general-13.3.0.tar.gz to /root/.ansible/tmp/ansible-local-19927f3pnx602/tmp8wl3zz8l/community-general-13.3.0-jko6clk0
community.crypto:3.3.0 was installed successfully
Installing 'community.general:13.3.0' to '/root/.ansible/collections/ansible_collections/community/general'
Downloading https://galaxy.ansible.com/api/v3/plugin/ansible/content/published/collections/artifacts/community-library_inventory_filtering_v1-1.1.5.tar.gz to /root/.ansible/tmp/ansible-local-19927f3pnx602/tmp8wl3zz8l/community-library_inventory_filtering_v1-1.1.5-02wwtbi2
community.general:13.3.0 was installed successfully
Installing 'community.library_inventory_filtering_v1:1.1.5' to '/root/.ansible/collections/ansible_collections/community/library_inventory_filtering_v1'
community.library_inventory_filtering_v1:1.1.5 was installed successfully
```

6- Create the vault with your secrets, starting from the example file

```bash
$ cp inventory/group_vars/all/vault.yml.example inventory/group_vars/all/vault.yml
$ vi inventory/group_vars/all/vault.yml
$ cat inventory/group_vars/all/vault.yml | grep -v '#'
---
secure_password: "Mystrongpassword123!"
rh_activation_key: "xxx"
rh_org_id: "xxx"
htpasswd_admin_password: "Mystrongpassword123!"
```

7- Encrypt the vault. (Remember the vault password)

```bash
$ make vault-encrypt
ansible-vault encrypt inventory/group_vars/all/vault.yml \
  --ask-vault-pass
New Vault password:
Confirm New Vault password:
Encryption successful
```

8- Drop in the pull secret you downloaded earlier and encrypt it with the same vault password

```bash
$ vi files/pull-secret.txt
$ make pull-secret-encrypt
ansible-vault encrypt files/pull-secret.txt \
  --ask-vault-pass
New Vault password:
Confirm New Vault password:
Encryption successful
```

9- Run the commands to prepare the hypervisor and the network

```bash
make prepare-hypervisor
ansible-playbook  --ask-vault-pass   playbooks/02-prepare-hypervisor.yml
Vault password:

PLAY [Prepare hypervisor(s)] ************************************************************************************************************************************************************************************************************************

TASK [Gathering Facts] ******************************************************************************************************************************************************************************************************************************
ok: [localhost]

TASK [hypervisor : Install base packages] ***********************************************************************************************************************************************************************************************************
[WARNING]: Collection community.general does not support Ansible version 2.16.19
included: /root/ocp-assisted-in-the-jars/roles/hypervisor/tasks/packages.yml for localhost

TASK [hypervisor : Register RHEL subscription] ******************************************************************************************************************************************************************************************************
skipping: [localhost]

TASK [hypervisor : Install base hypervisor packages] ************************************************************************************************************************************************************************************************
changed: [localhost]

TASK [hypervisor : Enable and start libvirtd] *******************************************************************************************************************************************************************************************************
changed: [localhost]

TASK [hypervisor : Configure nested virtualization] *************************************************************************************************************************************************************************************************
included: /root/ocp-assisted-in-the-jars/roles/hypervisor/tasks/nested_virt.yml for localhost

TASK [hypervisor : Detect CPU vendor] ***************************************************************************************************************************************************************************************************************
ok: [localhost]

TASK [hypervisor : Set KVM module name] *************************************************************************************************************************************************************************************************************
ok: [localhost]

TASK [hypervisor : Configure nested virtualization in modprobe] *************************************************************************************************************************************************************************************
changed: [localhost]

TASK [hypervisor : Check if nested virtualization is active] ****************************************************************************************************************************************************************************************
ok: [localhost]

TASK [hypervisor : Warn if nested virtualization requires reboot] ***********************************************************************************************************************************************************************************
skipping: [localhost]

TASK [hypervisor : Configure iptables NAT and port forwarding] **************************************************************************************************************************************************************************************
included: /root/ocp-assisted-in-the-jars/roles/hypervisor/tasks/iptables.yml for localhost

TASK [hypervisor : Enable iptables service to restore rules on boot (RHEL/CentOS)] ******************************************************************************************************************************************************************
changed: [localhost]

TASK [hypervisor : Enable IP forwarding] ************************************************************************************************************************************************************************************************************
changed: [localhost]

TASK [hypervisor : Configure NAT masquerade for baremetal network] **********************************************************************************************************************************************************************************
changed: [localhost]

TASK [hypervisor : Allow forwarding from baremetal network] *****************************************************************************************************************************************************************************************
changed: [localhost]

TASK [hypervisor : Allow forwarding to baremetal network] *******************************************************************************************************************************************************************************************
changed: [localhost]

TASK [hypervisor : DNAT port 443 to ingress VIP] ****************************************************************************************************************************************************************************************************
changed: [localhost]

TASK [hypervisor : DNAT port 6443 to API VIP] *******************************************************************************************************************************************************************************************************
changed: [localhost]

RUNNING HANDLER [hypervisor : Save iptables] ********************************************************************************************************************************************************************************************************
changed: [localhost]

PLAY RECAP ******************************************************************************************************************************************************************************************************************************************
localhost                  : ok=18   changed=11   unreachable=0    failed=0    skipped=2    rescued=0    ignored=0


PLAYBOOK RECAP **************************************************************************************************************************************************************************************************************************************
Playbook run took 0 days, 0 hours, 1 minutes, 21 seconds
```

```bash
$ make prepare-network
ansible-playbook  --ask-vault-pass   playbooks/prepare-network.yml
Vault password:

PLAY [Prepare network on hypervisor(s)] *************************************************************************************************************************************************************************************************************

TASK [Gathering Facts] ******************************************************************************************************************************************************************************************************************************
ok: [localhost]

TASK [network : Create libvirt NAT network] *********************************************************************************************************************************************************************************************************
included: /root/ocp-assisted-in-the-jars/roles/network/tasks/nat.yml for localhost

TASK [network : Check if libvirt network exists] ****************************************************************************************************************************************************************************************************
ok: [localhost]

TASK [network : Template libvirt network XML] *******************************************************************************************************************************************************************************************************
changed: [localhost]

TASK [network : Define libvirt network] *************************************************************************************************************************************************************************************************************
changed: [localhost]

TASK [network : Remove temporary network XML] *******************************************************************************************************************************************************************************************************
changed: [localhost]

TASK [network : Start libvirt network] **************************************************************************************************************************************************************************************************************
changed: [localhost]

TASK [network : Enable libvirt network autostart] ***************************************************************************************************************************************************************************************************
changed: [localhost]

TASK [network : Configure port forwarding] **********************************************************************************************************************************************************************************************************
included: /root/ocp-assisted-in-the-jars/roles/network/tasks/portfw.yml for localhost

TASK [network : Enable IP forwarding] ***************************************************************************************************************************************************************************************************************
ok: [localhost]

TASK [network : DNAT port 443 to ingress VIP] *******************************************************************************************************************************************************************************************************
ok: [localhost]

TASK [network : DNAT port 6443 to API VIP] **********************************************************************************************************************************************************************************************************
ok: [localhost]

TASK [network : Ensure libvirt hooks directory exists (NAT mode)] ***********************************************************************************************************************************************************************************
changed: [localhost]

TASK [network : Install libvirt network hook to allow forwarded ports (NAT mode)] *******************************************************************************************************************************************************************
changed: [localhost]

TASK [network : Apply the libvirt forward-allow rules now (NAT mode)] *******************************************************************************************************************************************************************************
changed: [localhost]

PLAY RECAP ******************************************************************************************************************************************************************************************************************************************
localhost                  : ok=15   changed=8    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0


PLAYBOOK RECAP **************************************************************************************************************************************************************************************************************************************
Playbook run took 0 days, 0 hours, 0 minutes, 3 seconds
```

10- Place the RHEL 10 image where the automation expects it

```
$ mkdir /root/images/
```

From your laptop copy the image

```bash
$  scp ~/Downloads/rhel-10.2-x86_64-kvm.qcow2 root@162.55.94.253:/root/images
root@162.55.94.253's password:
rhel-10.2-x86_64-kvm.qcow2                                                                                                                                                                                         100% 1109MB   1.6MB/s   11:21
```

11- Run the read-only pre-flight checks. They validate KVM, nested virt, the network, disk and memory

```bash
$ make preflight
ansible-playbook  --ask-vault-pass   playbooks/preflight.yml
Vault password:

PLAY [Pre-flight validation (read-only)] ************************************************************************************************************************************************************************************************************

TASK [Gathering Facts] ******************************************************************************************************************************************************************************************************************************
ok: [localhost]

TASK [Check KVM modules are loaded] *****************************************************************************************************************************************************************************************************************
ok: [localhost]

TASK [Verify KVM module is present] *****************************************************************************************************************************************************************************************************************
ok: [localhost] => {
    "changed": false,
    "msg": "All assertions passed"
}

TASK [Check libvirtd is running] ********************************************************************************************************************************************************************************************************************
ok: [localhost]

TASK [Verify libvirtd is active] ********************************************************************************************************************************************************************************************************************
ok: [localhost] => {
    "changed": false,
    "msg": "All assertions passed"
}

TASK [Check libvirt network is active (NAT mode)] ***************************************************************************************************************************************************************************************************
ok: [localhost]

TASK [Verify libvirt network is active (NAT mode)] **************************************************************************************************************************************************************************************************
ok: [localhost] => {
    "changed": false,
    "msg": "All assertions passed"
}

TASK [Check bridge exists (bridge mode)] ************************************************************************************************************************************************************************************************************
skipping: [localhost]

TASK [Verify bridge is present (bridge mode)] *******************************************************************************************************************************************************************************************************
skipping: [localhost]

TASK [Check IP forwarding] **************************************************************************************************************************************************************************************************************************
ok: [localhost]

TASK [Verify IP forwarding is enabled] **************************************************************************************************************************************************************************************************************
ok: [localhost] => {
    "changed": false,
    "msg": "All assertions passed"
}

TASK [Check nested virtualization (Intel)] **********************************************************************************************************************************************************************************************************
ok: [localhost]

TASK [Check nested virtualization (AMD)] ************************************************************************************************************************************************************************************************************
ok: [localhost]

TASK [Verify nested virtualization is enabled] ******************************************************************************************************************************************************************************************************
ok: [localhost] => {
    "changed": false,
    "msg": "All assertions passed"
}

TASK [Check available disk space in image directory] ************************************************************************************************************************************************************************************************
ok: [localhost]

TASK [Parse available disk space] *******************************************************************************************************************************************************************************************************************
ok: [localhost]

TASK [Verify sufficient disk space (minimum 500G)] **************************************************************************************************************************************************************************************************
ok: [localhost] => {
    "changed": false,
    "msg": "All assertions passed"
}

TASK [Calculate available memory (RAM + swap)] ******************************************************************************************************************************************************************************************************
ok: [localhost]

TASK [Calculate required RAM for VMs on this hypervisor] ********************************************************************************************************************************************************************************************
ok: [localhost]

TASK [Verify sufficient memory (RAM + swap)] ********************************************************************************************************************************************************************************************************
ok: [localhost] => {
    "changed": false,
    "msg": "All assertions passed"
}

TASK [Check RHEL base image exists] *****************************************************************************************************************************************************************************************************************
ok: [localhost]

TASK [Verify base image is present] *****************************************************************************************************************************************************************************************************************
ok: [localhost] => {
    "changed": false,
    "msg": "All assertions passed"
}

TASK [Pre-flight checks passed] *********************************************************************************************************************************************************************************************************************
ok: [localhost] => {
    "msg": [
        "All pre-flight checks passed on localhost",
        "  KVM: OK",
        "  libvirtd: OK",
        "  Network (nat): OK",
        "  IP forwarding: OK",
        "  Nested virt: OK",
        "  Disk space: 926G available",
        "  Memory: 128191MB RAM + 16366MB swap = 144557MB (118784MB required)",
        "  Base image: OK"
    ]
}

PLAY RECAP ******************************************************************************************************************************************************************************************************************************************
localhost                  : ok=21   changed=0    unreachable=0    failed=0    skipped=2    rescued=0    ignored=0


PLAYBOOK RECAP **************************************************************************************************************************************************************************************************************************************
Playbook run took 0 days, 0 hours, 0 minutes, 3 seconds
```

11- Generate the SSH key pair the Assisted Installer will inject into the nodes, and print the public key

```bash
$ make ssh-key
ansible-playbook  --ask-vault-pass   playbooks/01-create-ssh-key.yml
Vault password:
[WARNING]: Collection community.crypto does not support Ansible version 2.16.19

PLAY [Create SSH key pair] **************************************************************************************************************************************************************************************************************************

TASK [ssh_key : Ensure SSH key directory exists] ****************************************************************************************************************************************************************************************************
changed: [localhost]

TASK [ssh_key : Generate SSH key pair] **************************************************************************************************************************************************************************************************************
changed: [localhost]

PLAY RECAP ******************************************************************************************************************************************************************************************************************************************
localhost                  : ok=2    changed=2    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0


PLAYBOOK RECAP **************************************************************************************************************************************************************************************************************************************
Playbook run took 0 days, 0 hours, 0 minutes, 0 seconds
```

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


