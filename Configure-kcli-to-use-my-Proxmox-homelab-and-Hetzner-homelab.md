This page covers configuring kcli against a Proxmox VE provider and provisioning VMs from cloud images. Installation is covered in How to Install kcli.

## Prerequisites
- kcli installed
- proxmox ve installed 
- proxmox API token

## Steps
1- Create `~/.kcli` directory

```bash
$ mkdir -p ~/.kcli
```

2- Add the following content in `~/.kcli/config.yml`

```yaml
default:
  client: homelab
  pool: pve/local-lvm

homelab:
  type: proxmox
  host: 192.168.178.41
  user: root@pam
  auth_token_name: testtoken
  auth_token_secret: ?secret
  pool: pve/zfs_all
  imagepool: pve/zfs_all
  network: pve/vmbr0
  node: pve
  verify_ssl: false

hetznerlab:
  type: proxmox
  host: 162.55.94.253
  user: root@pam
  auth_token_name: kcli-token
  auth_token_secret: ?secret
  pool: pve/rpool
  network: pve/vmbr0
  node: pve-hetzner
  verify_ssl: false
```

3- add the token secret for every cluster in `~/.kcli/secrets.yml`

```yaml
homelab:
  auth_token_secret: xxx

hetznerlab:
  auth_token_secret: xxx
```

4- verify the connection

```bash
$ cli list host
+------------+---------+---------+---------+
| Client     |   Type  | Enabled | Current |
+------------+---------+---------+---------+
| hetznerlab | proxmox |   True  |         |
| homelab    | proxmox |   True  |    X    |
+------------+---------+---------+---------+
```

5- Run a command against a cluster

```bash
$ kcli -C homelab list vm
+---------------------------+--------+----------------+---------------+------+---------+
|            Name           | Status |       Ip       |     Source    | Plan | Profile |
+---------------------------+--------+----------------+---------------+------+---------+
|           ai-vm           |  down  |                |               |      |         |
|       ansible-server      |  down  |                |               |      |         |
|         clone-tank        |  down  |                |               |      |         |
|       red-ctlplane-0      |   up   | 192.168.178.83 | centos9stream | red  |  kvirt  |
| rhel10-server-ansiblecore |  down  |                |               |      |         |
|         test-clone        |  down  |                |               |      |         |
|           tfe-01          |   up   |                |               |      |         |
|            vm1            |  down  |                |               |      |         |
|       windows-vm-ad       |  down  |                |               |      |         |
|     windows-vm-ad-adfs    |  down  |                |               |      |         |
|     windows-vm-ad-adfs    |  down  |                |               |      |         |
|      windows-vm-test      |  down  |                |               |      |         |
+---------------------------+--------+----------------+---------------+------+---------+
```
