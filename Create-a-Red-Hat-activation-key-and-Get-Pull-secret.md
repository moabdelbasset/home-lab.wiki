This page explains how to create a RedHat activation key and get pull secret.

This is one of the steps of installing Openshift cluster.

## Attribution

This documentation was created based on the steps and guidance provided in the original document by Amedeos. I followed and adapted the documented steps to create this version for my own use.

**Original Document link:** [Install an OpenShift lab on a single Hetzner server with the Assisted Installer](https://amedeos.github.io/openshift/2026/06/29/Install-OpenShift-Assisted-Installer-lab-on-Hetzner.html)

## Steps

1- Login to [Registration Assitant](https://console.redhat.com/insights/registration)

2- Click on `Create Activation Key`

<img width="883" height="902" alt="image" src="https://github.com/user-attachments/assets/f43d4fd8-7fd3-4cca-a025-bea3dd7a48f1" />

3- Give the key a name

<img width="1071" height="832" alt="image" src="https://github.com/user-attachments/assets/c8ebb077-f4cd-4e92-a103-d992c0879bf1" />

4- Choose the Latest release workload

<img width="1101" height="897" alt="image" src="https://github.com/user-attachments/assets/c35025a6-401e-4eaf-b2fb-23b2420a9334" />

5- Set the system purpose – Red Hat Enterprise Linux Server is fine for a lab; the SLA and usage can stay Not defined

<img width="1101" height="897" alt="image" src="https://github.com/user-attachments/assets/abefbc40-1014-491c-8a45-5ecafe8c0e4f" />

6- Review and create the key

<img width="1080" height="840" alt="image" src="https://github.com/user-attachments/assets/5d68604f-1d51-4135-aba9-1f60a1127ab1" />

7- You need to copy the organization ID from [here](https://console.redhat.com/insights/connector/activation-keys)

<img width="1182" height="557" alt="image" src="https://github.com/user-attachments/assets/f24036f2-c142-46a9-9b1d-d1fed0bcb53f" />

8- From this [page](https://console.redhat.com/openshift/overview), click on `Create cluster`

<img width="1051" height="396" alt="image" src="https://github.com/user-attachments/assets/8ad4dbd0-a0c1-4a26-9ee6-46bf88ed7c29" />

9- Choose `local`

<img width="2137" height="456" alt="image" src="https://github.com/user-attachments/assets/562659dd-5c38-4a42-9e1d-b51c2dd3bb79" />

10- Click on `Copy pull secret`

<img width="991" height="778" alt="image" src="https://github.com/user-attachments/assets/a6dbfe65-fc6d-48b6-85b7-8e4b05f002b1" />



