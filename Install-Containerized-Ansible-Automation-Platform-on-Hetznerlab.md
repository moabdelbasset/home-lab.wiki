This page explains how to install Containerized Ansible Automation Platform on Hetznerlab

Reference document: https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.7/install-proc_installing_containerized_aap

Steps:
- Register the RHEL server

```bash
$ sudo subscription-manager register
Registering to: subscription.rhsm.redhat.com:443/subscription
Username: moabdelhakim
Password:
The system has been registered with ID: beda448e-692f-4d53-8966-204221c2e8d4
The registered system name is: aap-rhel9

WARNING

The yum/dnf plugins: /etc/dnf/plugins/subscription-manager.conf, /etc/dnf/plugins/product-id.conf were automatically enabled for the benefit of Red Hat Subscription Management. If not desired, use "subscription-manager config --rhsm.auto_enable_yum_plugins=0" to block this behavior.
```

- Check if the machine is registered.

```bash
$ subscription-manager identity
system identity: beda448e-692f-4d53-8966-204221c2e8d4
name: aap-rhel9
org name: Mobinil
org ID: 6854780```

- Install `ansible-core` package

```bash
$ dnf install ansible-core -y
```

- Install required packages

```bash
$ dnf install -y wget git-core rsync vim
```

- Add admin user and set password for this user

```bash
# adduser admin
[root@aap-rhel9 ~]# passwd admin
Changing password for user admin.
New password:
BAD PASSWORD: The password fails the dictionary check - it is based on a dictionary word
Retype new password:
passwd: all authentication tokens updated successfully.
[root@aap-rhel9 ~]#
```

- Download the AAP tar file from this [URL](https://access.redhat.com/downloads/content/480/ver=2.7/rhel---10/2.7/x86_64/product-software)

- Upload the AAP tar file on the server 

```bash
$ kcli scp -u admin ansible-automation-platform-containerized-setup-2.7-12.tar.gz aap-rhel9:/home/admin/
Copying file ansible-automation-platform-containerized-setup-2.7-12.tar.gz to aap-rhel9
```

- SSH to the server using admin user

```bash
$ kcli ssh app-rhel9
```

- Untar the uploaded file
```bash
$ tar -xvzf ansible-automation-platform-containerized-setup-2.7-12.tar.gz
```

- Change the name of the unarchived directory

```bash
$  mv ansible-automation-platform-containerized-setup-2.7-12 aap-install
````

- Change directory

```bash
$ cd aap-install
```

- Rename the directories

```bash
$ mv inventory inventory.original
$ mv inventory-growth inventory
```

- Update the inventory file as the following

```bash
$ cat inventory
# This is the AAP installer inventory file intended for the Container growth deployment topology.
# This inventory file expects to be run from the host where AAP will be installed.
# Please consult the Ansible Automation Platform product documentation about this topology's tested hardware configuration.
# https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.7/plan-ref_installation_deployment_models
#
# Please consult the docs if you're unsure what to add
# For all optional variables please consult the included README.md
# or the Ansible Automation Platform documentation:
# https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.7/install-con_aap_containerized_installation_intro

# This section is for your AAP Gateway host(s)
# -----------------------------------------------------
[automationgateway]
aap.aymantech.net

# This section is for your AAP Controller host(s)
# -----------------------------------------------------
[automationcontroller]
aap.aymantech.net

# This section is for your AAP Automation Hub host(s)
# -----------------------------------------------------
[automationhub]
aap.aymantech.net

# This section is for your AAP EDA Controller host(s)
# -----------------------------------------------------
[automationeda]
aap.aymantech.net

# This section is for your AAP Automation Metrics Service host(s)
# -----------------------------------------------------
[automationmetrics]
aap.aymantech.net

# This section is for your AAP Lightspeed host(s)
# -----------------------------------------------------
# [ansiblelightspeed]
# aap.aymantech.net

# This section is for your Ansible MCP Server host(s)
# -----------------------------------------------------
# [ansiblemcp]
# aap.aymantech.net

# This section is for the AAP database
# -----------------------------------------------------
[database]
aap.aymantech.net

[all:vars]
# Ansible
ansible_connection=local

# For a comprehensive list of all inventory file variables, see:
# https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.7/install-assembly_appendix_inventory_file_vars

# Common variables
# -----------------------------------------------------
postgresql_admin_username=postgres
postgresql_admin_password=Password123

registry_username=6854780|mayman
registry_password=xxx

redis_mode=standalone

# AAP Gateway
# -----------------------------------------------------
gateway_admin_password=Password123
gateway_pg_host=aap.aymantech.net
gateway_pg_password=Password123

# AAP Controller
# -----------------------------------------------------
controller_admin_password=Password123
controller_pg_host=aap.aymantech.net
controller_pg_password=Password123
controller_percent_memory_capacity=0.5

# AAP Automation Hub
# -----------------------------------------------------
hub_admin_password=Password123
hub_pg_host=aap.aymantech.net
hub_pg_password=Password123
hub_seed_collections=false

# AAP EDA Controller
# -----------------------------------------------------
eda_admin_password=Password123
eda_pg_host=aap.aymantech.net
eda_pg_password=Password123

# AAP Automation Metrics Service
# -----------------------------------------------------
automationmetrics_pg_host=aap.aymantech.net
automationmetrics_pg_password=Password123
automationmetrics_controller_read_pg_host=aap.aymantech.net
automationmetrics_controller_read_pg_password=Password123
[admin@aap-rhel9 aap-install]$
```

- Run the install command

```bash
$ ansible-playbook -i inventory ansible.containerized_installer.install
```

- Once the installation completes, login to https://aap.aymantech.net

- Select username and password and add your Red Hat account and password and from the drop down menu choose the subscription

<img width="1039" height="805" alt="image" src="https://github.com/user-attachments/assets/79d65364-054b-4321-a911-2f83f7afc588" />

- Select agree and click Next

<img width="1404" height="962" alt="image" src="https://github.com/user-attachments/assets/d9269fc8-09f8-448c-89fb-3897713445d8" />

- Click Finish

<img width="1067" height="569" alt="image" src="https://github.com/user-attachments/assets/0d1095c4-a9d0-4632-a4d4-18a10d68c3c2" />

- You should be able to see AAP dashboards

<img width="1728" height="1030" alt="image" src="https://github.com/user-attachments/assets/a52e2448-d3f6-4f6e-a57c-854bf6799222" />

