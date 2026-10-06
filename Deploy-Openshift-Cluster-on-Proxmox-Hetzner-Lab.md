This page explains how to deploy Openshift Cluster on Proxmox server

I used my Hetzner Proxmox homelab with the cloudflare tunnel network 10.10.10.0/24

## Prerequisites 
- Proxmox Installed
- kcli installed
- kcli connected to Hetzner Proxmox

## Steps:

- Download the pull secret from [console.redhat.com](https://console.redhat.com/openshift/install/pull-secret)

- Create the configuration file `ocp-hetzner.yml`

```yaml
# OpenShift compact 3-node cluster on Hetzner Proxmox (kcli)
cluster: ocp
domain: lab.aymantech.net
version: stable
tag: '4.20'                     # the OpenShift version you want
pull_secret: /Users/mayman/ocp/openshift_pull.json  # Pull secret downloaded from previous step

# Network: your private NAT bridge
network: vmbr1                  # from 'kcli list network'
machine_cidr: 10.10.10.0/24     # subnet of that bridge
api_ip: 10.10.10.7             # free IP, outside DHCP range
ingress_ip: 10.10.10.6          # free IP, outside DHCP range

# Storage
pool: local-dir            # from 'kcli list pool'
disk_size: 120
extra_disks: [80]               # 2nd disk per node for LVM Storage (optional)

# Topology & sizing (~100 GB RAM total)
ctlplanes: 3
workers: 0
ctlplane_numcpus: 12
ctlplane_memory: 24576
```

- Run the command 

```bash
$ kcli create kube openshift --paramfile=ocp-hetzner.yml
Deploying on client hetznerlab
Deploying cluster ocp
Using stable version
Redownloading openshift-install as found version doesn't match requirements
Downloading openshift-install from https://mirror.openshift.com/pub/openshift-v4/arm64/clients/ocp/stable-4.20
Move downloaded openshift-install somewhere in your PATH if you want to reuse it
Using installer version 4.20.40
Using image rhcos-9-6-20260818-0-openstack-x86-64-qcow2
Forcing release image to x86_64
WARNING Found override for release image (quay.io/openshift-release-dev/ocp-release:4.20.40-x86_64). Release Image Architecture is unknown
INFO Consuming Install Config from target directory
WARNING Making control-plane schedulable by setting MastersSchedulable to true for Scheduler cluster settings
INFO Successfully populated MCS CA cert information: root-ca 2036-10-03T19:35:48Z 2026-10-06T19:35:48Z
INFO Successfully populated MCS TLS cert information: root-ca 2036-10-03T19:35:48Z 2026-10-06T19:35:48Z
INFO Manifests created in: /Users/mayman/.kcli/clusters/ocp, /Users/mayman/.kcli/clusters/ocp/manifests and /Users/mayman/.kcli/clusters/ocp/openshift
Skipping empty manifest /Users/mayman/.kcli/clusters/ocp/000_capi-namespace.yaml
WARNING Found override for release image (quay.io/openshift-release-dev/ocp-release:4.20.40-x86_64). Please be warned, this is not advised
INFO Consuming Master Machines from target directory
INFO Consuming Common Manifests from target directory
INFO Consuming OpenShift Install (Manifests) from target directory
INFO Consuming Worker Machines from target directory
INFO Consuming Openshift Manifests from target directory
INFO Ignition-Configs created in: /Users/mayman/.kcli/clusters/ocp and /Users/mayman/.kcli/clusters/ocp/auth
Using keepalived virtual_router_id 67
Using 10.10.10.7 for api vip....
Deploying bootstrap
Deploying Vms...
Merging ignition data from existing /Users/mayman/.kcli/clusters/ocp/bootstrap.ign for ocp-bootstrap
Waiting for image disk 0 to be resized
ocp-bootstrap deployed on hetznerlab
Deploying ctlplanes
Deploying Vms...
Merging ignition data from existing /Users/mayman/.kcli/clusters/ocp/ctlplane.ign for ocp-ctlplane-0
Waiting for image disk 0 to be resized
ocp-ctlplane-0 deployed on hetznerlab
Merging ignition data from existing /Users/mayman/.kcli/clusters/ocp/ctlplane.ign for ocp-ctlplane-1
Waiting for image disk 0 to be resized
ocp-ctlplane-1 deployed on hetznerlab
Merging ignition data from existing /Users/mayman/.kcli/clusters/ocp/ctlplane.ign for ocp-ctlplane-2
Waiting for image disk 0 to be resized
ocp-ctlplane-2 deployed on hetznerlab
INFO Waiting up to 20m0s (until 9:57PM CEST) for the Kubernetes API at https://api.ocp.lab.aymantech.net:6443...
INFO API v1.33.13 up
INFO Waiting up to 45m0s (until 10:26PM CEST) for bootstrapping to complete...
INFO Waiting for the bootstrap etcd member to be removed...
INFO Bootstrap etcd member has been removed
INFO It is now safe to remove the bootstrap resources
INFO Time elapsed: 26m8s
Launching install-complete step. It will be retried twice in case of timeout
INFO Waiting up to 40m0s (until 10:43PM CEST) for the cluster at https://api.ocp.lab.aymantech.net:6443 to initialize...
E1006 22:06:38.872501   58984 reflector.go:166] "Unhandled Error" err="k8s.io/client-go/tools/watch/informerwatcher.go:146: Failed to watch *v1.ClusterVersion: Get \"https://api.ocp.lab.aymantech.net:6443/apis/config.openshift.io/v1/clusterversions?allowWatchBookmarks=true&fieldSelector=metadata.name%3Dversion&resourceVersion=23633&timeoutSeconds=329&watch=true\": dial tcp 10.10.10.7:6443: connect: network is unreachable" logger="UnhandledError"
E1006 22:11:20.555428   58984 reflector.go:166] "Unhandled Error" err="k8s.io/client-go/tools/watch/informerwatcher.go:146: Failed to watch *v1.ClusterVersion: Get \"https://api.ocp.lab.aymantech.net:6443/apis/config.openshift.io/v1/clusterversions?allowWatchBookmarks=true&fieldSelector=metadata.name%3Dversion&resourceVersion=27246&timeoutSeconds=485&watch=true\": dial tcp 10.10.10.7:6443: connect: network is unreachable" logger="UnhandledError"
INFO Waiting up to 30m0s (until 10:45PM CEST) to ensure each cluster operator has finished progressing...
INFO All cluster operators have completed progressing
INFO Checking to see if there is a route at openshift-console/console...
INFO Install complete!
INFO To access the cluster as the system:admin user when using 'oc', run
INFO     export KUBECONFIG=/Users/mayman/.kcli/clusters/ocp/auth/kubeconfig
INFO Access the OpenShift web-console here: https://console-openshift-console.apps.ocp.lab.aymantech.net
INFO Login to the console with user: "kubeadmin", and password: "xxx"
INFO Time elapsed: 12m28s
Deleting ocp-bootstrap
```

- Access the Openshift console with user `kubeadmin` and the password provided

<img width="1716" height="1024" alt="image" src="https://github.com/user-attachments/assets/e2e7bd11-56fc-4857-a958-cb52d3d9516b" />


- From CLI

```bash
$ export KUBECONFIG=/Users/mayman/.kcli/clusters/ocp/auth/kubeconfig
$ oc get nodes
NAME                               STATUS   ROLES                         AGE   VERSION
ocp-ctlplane-0.lab.aymantech.net   Ready    control-plane,master,worker   49m   v1.33.13
ocp-ctlplane-1.lab.aymantech.net   Ready    control-plane,master,worker   49m   v1.33.13
ocp-ctlplane-2.lab.aymantech.net   Ready    control-plane,master,worker   49m   v1.33.13
```