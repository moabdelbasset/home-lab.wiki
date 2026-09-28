kubie merges contexts from several files.

This page explains how to install kubie and manage multiple clusters with it

I have deployed yellow blue green K3s clusters

Steps:

1- Install kubie

```
$ brew install kubie
```

2- Create a directory

```
$ mkdir -p ~/.kube/configs
```

3- Copy the context file

```
$ cp ~/.kcli/clusters/green/auth/kubeconfig ~/.kube/configs/kcli-green.yaml
```

4- open the context file and change every default to green 

```
clusters:
- cluster:
    ...
  name: green              # was: default
contexts:
- context:
    cluster: green         # was: default
    user: green      # was: default
  name: green
current-context: green
users:
- name: green        # was: default
  user:
    ...
```

5- run the commands

```
$ kubie lint
$ kubie ctx green
$ kubectl get nodes
NAME               STATUS   ROLES           AGE     VERSION
green-ctlplane-0   Ready    control-plane   5m11s   v1.36.4+k3s1
green-worker-0     Ready    <none>          3m38s   v1.36.4+k3s1
```

6- repeat the same steps above with other clusters

7- to swtich between clusters you can run the command kubie ctx command

```
$ kubectl get nodes
NAME               STATUS   ROLES           AGE     VERSION
green-ctlplane-0   Ready    control-plane   5m11s   v1.36.4+k3s1
green-worker-0     Ready    <none>          3m38s   v1.36.4+k3s1
$  kubie ctx blue
$ kubectl get nodes
NAME              STATUS   ROLES           AGE   VERSION
blue-ctlplane-0   Ready    control-plane   54m   v1.36.4+k3s1
blue-worker-0     Ready    <none>          52m   v1.36.4+k3s1
```