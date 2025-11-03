# Lab 2 : Clustering Proxmox

date : 3/11/2025

group 3

Participating students :  Pierrard Marie, Macedon Raisa, SCHOONYANS Ann-Lore

## Current Ifrastructure State

`image du plan global`

<img width="821" height="760" alt="image" src="https://github.com/user-attachments/assets/0f4b8bf7-d40d-46a3-ae86-74b9b7e7d4b8" />


## Network preparation 

| Network Name | Purpose | IP Subnet (CIDR) | Default Gateway | Devices | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **stuMgm** | **Management Network** | `172.31.80.0/24` | `172.31.80.254` | Firewall MGMT interface, Hypervisor MGMT Interfaces, Jump Server | Used for administering the firewall and hypervisors. |
| **stuWan** | **WAN/Internet Access** | `172.31.90.0/24` | `172.31.90.254` | Firewall WAN interface | Provides access to the internet and the wider EPHEC network. |
| **stuVmNet** | **VM Network** | `10.3.0.0/24` | `10.3.0.254` | Firewall VMNet sub-interface (VLAN GID), VM network bridge on hypervisor, VMs | Used for guest VM traffic. |
| **stuMig** | **Migration Network** | `10.250.0.0/24` | - | Hypervisor Migration Interfaces | Reserved for VM migration traffic. |
| **stuSan** | **SAN Network** | `10.250.1.0/24` | - | Hypervisor SAN Interfaces | Reserved for Storage Area Network traffic. |


### Bridges creation on each proxmox

- Bridge San linked with the physical interface connected to the network 'stuSan' set with the MTU to 9000
In order to set the interface at this MTU, the network card must have the same value on the HYP01.

<img width="627" height="396" alt="Capture d&#39;écran 2025-10-23 163047" src="https://github.com/user-attachments/assets/2f76efd7-3d94-4a15-87f4-1de21cb7d2b4" />

<img width="912" height="522" alt="Capture d&#39;écran 2025-10-23 163731" src="https://github.com/user-attachments/assets/f25fb9b8-8d5c-45d1-b296-11c372806231" />


- Bridge migration linked with the physical interface connected to the 'stuMig' network
- Bridge vmNet that does not have an IP, the VLANs on it are enabled. It is linked with the physical interface connected to the 'stuVmNet' network

The procedure is the same for all the bridges. 

After applying the changes, the final result is as follows :


<img width="1228" height="453" alt="Capture d&#39;écran 2025-10-23 163707" src="https://github.com/user-attachments/assets/504c56fb-903d-4908-9e51-5e53ed23fe34" />



Réseau / Interface | Hyperviseur 1 (Hyp 1) | Hyperviseur 2 (Hyp 2) | Rôle / Description
-- | -- | -- | --
Interface de Management | 10.250.0.3 | 10.250.0.103 | Accès à l'interface graphique Proxmox.
Bridge san | 10.250.0.3/24 | 10.250.0.13/24 | Réseau de stockage SAN (Connecté à stuSan, MTU 9000) 
Bridge migration | 10.250.1.3/24 | 10.250.1.13/24 |Réseau dédié à la Migration des VMs (Connecté à stuMig) 
Portail iSCSI (SAN) | 10.250.0.23 | 10.250.0.23 | Adresse du serveur de stockage iSCSI 
Bridge vmNet | Pas d'IP  | Pas d'IP  | Réseau pour les VMs, avec VLANs activés (Connecté à stuVmNet)


### Cluster creation 

This step starts on the fisrt proxmox which will create the cluster and will be able to receive other hosts based on a shared key.

<img width="831" height="296" alt="Capture d&#39;écran 2025-10-23 163926" src="https://github.com/user-attachments/assets/1c4a9d4e-e19e-4b72-9fcb-bbbb5e9e856c" />

The cluster being created, a key will allow us to join it from the second proxmox.

On the second proxmox we will have to copy it but also have the password to the proxmox, its IP and the IP of the cluster.

<img width="820" height="330" alt="Capture d&#39;écran 2025-10-23 164025" src="https://github.com/user-attachments/assets/70d96194-475a-40e5-a22c-b5e881617a8a" />

To be sure the cluster had been created, on the first proxmox, we must have the name of both hypervisers.

<img width="395" height="184" alt="Capture d&#39;écran 2025-10-23 164833" src="https://github.com/user-attachments/assets/08bd6a8d-f215-4eea-903e-b201560e521a" />

Once the cluster is done, we must have the migration network configured by adding the IP of the bridge migration on the first proxmox.

<img width="1114" height="780" alt="Capture d&#39;écran 2025-10-23 164954" src="https://github.com/user-attachments/assets/a6c90086-58a8-432c-9bbe-7be69e79d132" />

### SAN configuration 

In order to link the two hypervisers to the same SAN we will configure a iSCSI which is a storage network protocol .

<img width="827" height="429" alt="Capture d&#39;écran 2025-10-23 165405" src="https://github.com/user-attachments/assets/83cb883b-91a1-4b69-8073-6a21c396b2ef" />

For the next step, we have to configure the LVM (logical volume manager) so both proxmox know on which storage to be based. 

<img width="666" height="434" alt="image" src="https://github.com/user-attachments/assets/ce7f877a-29be-4bd8-9cea-dc2a6d70f3f8" />


<img width="1222" height="367" alt="image" src="https://github.com/user-attachments/assets/a97e5184-4088-4a5d-bb1f-11ab787454d1" />

## Validation

The two hypervizors can ping each other.

<img width="972" height="360" alt="image" src="https://github.com/user-attachments/assets/9a34c099-54b3-41c5-8e24-9b13b0f23a50" />

Once done, from one of the hypervizors we are going to migrate the VM to the other one.

<img width="826" height="626" alt="image" src="https://github.com/user-attachments/assets/baea5898-6e85-474b-a574-0d065055c539" />


<img width="742" height="416" alt="image" src="https://github.com/user-attachments/assets/177e6311-e352-4305-a673-0e4df278aa34" />





# ISSUES ENCOUNTERED 

As we had to make the LVM (logical volume manager) we encoutered an issue regarding the volume to be choosen. There was no volume with our name groupe specified. Whithout the possibility to contact our teachers , we could not finish the lab and make the verifications.

<img width="936" height="593" alt="Capture d&#39;écran 2025-10-23 170328" src="https://github.com/user-attachments/assets/f6b903cd-1484-4b84-9ed5-e5a887a00f39" />

<img width="702" height="489" alt="Capture d&#39;écran 2025-10-23 170312" src="https://github.com/user-attachments/assets/da3dd748-3f08-494a-8bdc-e0bc2ac13972" />

There was technicaly no problem with the volume to choose but we had to be careful to be on the right hypervizor when link the volume.

The migration couldn't succeed because we have to detache the local disk 

<img width="660" height="270" alt="image" src="https://github.com/user-attachments/assets/bec8ce65-2333-4265-98e9-af3fb1fbea19" />

<img width="1198" height="648" alt="image" src="https://github.com/user-attachments/assets/95bc79d9-bc18-44ee-b2b0-0b21eb6f7a54" />






