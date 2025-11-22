# Labo 3 : Active Directory 

date : 3/11/2025

group 3

Participating students :  Pierrard Marie, Macedon Raisa, SCHOONYANS Ann-Lore

# Storage modifications

## Empty local storage
The local storage contained the debian image that is easly removed. 

<img width="1186" height="186" alt="image" src="https://github.com/user-attachments/assets/c70418b8-c7d4-46c0-a781-9e0c0a4a7d42" />



## ZFS removal 

The ZFS has to be removed from the Datacenter in a first time.

<img width="1018" height="358" alt="image" src="https://github.com/user-attachments/assets/a3d662e7-6de7-4e23-8828-338b5b61a14b" />

Then the pool created earlier called ZFS must also be removed from the hypervisors' disks using : 

`zpool detroy ZFS`

Header can remain not deleted and still on the disk, use `lsblk -f` to display the Storage division

Once identified the disk ZFS is still alocate , delete completely using `wipefs -a /dev/vdb`

<img width="846" height="326" alt="image" src="https://github.com/user-attachments/assets/45ae1fc4-ee47-4313-b815-26fe8b323087" />


<img width="604" height="328" alt="image" src="https://github.com/user-attachments/assets/7a8fb711-6323-4e21-8126-f62597139415" />


## New directory storage 

`lsblk -f` to display the Storage division

Once the old ZFS disk is available, we can fromat it to receive our ISOs, so create a partition on it .

<img width="865" height="983" alt="image" src="https://github.com/user-attachments/assets/2881aab4-307c-4d6f-8fe4-1e503f4fa417" />

On the second step , we are going to mount the image as if it is the file we created with `mkdir /iso_storage` on our hypervisor.

<img width="858" height="256" alt="image" src="https://github.com/user-attachments/assets/3e4369c3-227e-47de-86c9-a93130070f7f" />

<img width="1109" height="868" alt="image" src="https://github.com/user-attachments/assets/79e73c3c-ceaa-4a9d-8074-4e64b0c4a055" />

[Lien iso windows](https://go.microsoft.com/fwlink/?linkid=2293312&clcid=0x409&culture=en-us&country=us)

Iso is installed on the new storaged dedicated to it 

<img width="1236" height="154" alt="image" src="https://github.com/user-attachments/assets/d64d7de5-8932-4e4b-b307-73f41ea560bd" />

## VM installation

<img width="1125" height="433" alt="image" src="https://github.com/user-attachments/assets/b7eaa34d-506b-4e45-9811-b616d90687c2" />

System must be connected to the LVM storage in order to get the 50Gb

<img width="1138" height="593" alt="image" src="https://github.com/user-attachments/assets/bddca530-f2fb-43c4-b667-7180e11f0089" />

### Recap 

<img width="1072" height="644" alt="image" src="https://github.com/user-attachments/assets/15900656-c725-4a67-b7bc-f62fe727edcf" />

## VM 2

Yet, we haven't configured Windows on the first VM. In consequence, we can clone the VM to make a second one.

## Virtio Win

Downloading the iso in a file we can share to the VM.

<img width="900" height="453" alt="image" src="https://github.com/user-attachments/assets/74910d0e-60ef-4fe8-9aba-0816fa9b1dae" />

Here iso_storage file will also be the file for virtio-win.iso

<img width="1024" height="731" alt="image" src="https://github.com/user-attachments/assets/a277bada-7dc3-4ccc-85ec-49db7f63b8ac" />

## Windows Installation

<img width="904" height="477" alt="image" src="https://github.com/user-attachments/assets/ef1a7417-d9ef-4658-937d-74dd276975b4" />

<img width="849" height="536" alt="image" src="https://github.com/user-attachments/assets/128fdf7a-547a-4562-ab26-868adcb07a20" />

Choose the correct VirtIO disk driver

<img width="510" height="536" alt="image" src="https://github.com/user-attachments/assets/67c492b7-345e-4ec3-a256-f54d18b53af5" />

Create the partition with a size of 50GB

<img width="979" height="343" alt="image" src="https://github.com/user-attachments/assets/ef43c970-4b81-4b4f-9007-8ddaa804b2a5" />

We select Partition 3 to install the OS 

<img width="988" height="326" alt="image" src="https://github.com/user-attachments/assets/9cc855b4-2ecf-4b78-94aa-b64c8b657d83" />

Then, you install the configuration of the VM.

<img width="810" height="318" alt="image" src="https://github.com/user-attachments/assets/c7b6d205-a8a1-4ed4-8fb6-e93944fbbf5c" />

When you finalise the installation, you arrives on this page, the server management where you can configure the network, the policies and fonctionnalities.

Repeat the same steps for the second VM.

## Domain configuration

We are configure the Domain Controller so the first Vm that we created. In the local server, wa change their nane in DC-01 for the first Domain Controller. Resart your VM, so the chagement will be save.

<img width="1235" height="586" alt="image" src="https://github.com/user-attachments/assets/c1b6f530-f583-448b-9143-dacfa0300b8b" />

You can configure the right time zone

<img width="905" height="710" alt="image" src="https://github.com/user-attachments/assets/66d6ce4d-489a-4b6b-8cfb-7cf2df594c81" />

We configure now the stactic IP

<img width="1498" height="676" alt="image" src="https://github.com/user-attachments/assets/84e46bf2-41a5-418c-840c-e215986a7fa3" />






# Issures encountered 

On local storage we tried to download the ISO but the amount of space was unavailable. We had to use the available disks as the one previously for the ZFS 

<img width="796" height="110" alt="image" src="https://github.com/user-attachments/assets/622ad968-d82d-4bd4-afa4-de20c4e1cce0" />




### Questions 

1. What does the acronym "fsmo" stand for in this course? Briefly explain the
associated concept.

The acronyme "FSMO" stands for Flexible Single Master Operations which designes specialised roles given to an only domain controller. He has to manage specific operations to avoid collisions. We can count 5 roles on two levels. 
  - Forest level :  Schema master, Domain naming master
  - Domain level : RID master, PDC emulator and Infrastructure master

2. What is a GPO? What is it for?

Group Policy Objects are a set of rules and settings integrated into Windows Server that centralize the management of the user environment and the configuration of machines. They are used in an Active Directory environment to apply security, user environment, and domain computer settings.

3. In User Groups, what is the difference between a Security Group and a Distribution Group? What are the possible scopes of a Security Group and what does each scope mean?

Security groups allow you to manage user and computer access to shared IT resources. 

Distribution groups allow you to send emails to a set of users without the sender having to individually enter each recipient's email address.

There are 3 scopes of a Security Group : 
* Universal : On any domain within the same forest or trusting forests
* Global : On any domain in the same forest, or trusting domains or forests
* Domain Local : Within the same domain
