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

When you finish the installation, you arrive on this page: the Server Management, where you can configure the network, policies and features.

Repeat the same steps for the second VM.

## Domain configuration

We are configuring the Domain Controller on the first VM that we created. In the local server, we change its name to DC-01 for the first Domain Controller. Restart your VM so the change will be saved.

<img width="1235" height="586" alt="image" src="https://github.com/user-attachments/assets/c1b6f530-f583-448b-9143-dacfa0300b8b" />

Repeat the same for the Client 

<img width="394" height="469" alt="image" src="https://github.com/user-attachments/assets/0040cda2-9af8-4cfc-8481-d140ccd71217" />

You can also configure the correct time zone

<img width="905" height="710" alt="image" src="https://github.com/user-attachments/assets/66d6ce4d-489a-4b6b-8cfb-7cf2df594c81" />

Now we configure the stactic IP

<img width="1498" height="676" alt="image" src="https://github.com/user-attachments/assets/84e46bf2-41a5-418c-840c-e215986a7fa3" />

Verification : 

<img width="856" height="547" alt="image" src="https://github.com/user-attachments/assets/07e2805d-6da2-4db5-a9ba-c91adb3cac78" />

To configure the roles, go to Manage in the right-hand dashboard and select Add Roles and Features.

<img width="881" height="361" alt="image" src="https://github.com/user-attachments/assets/07cff083-d919-4212-be87-3aebc6a48228" />

<img width="877" height="593" alt="image" src="https://github.com/user-attachments/assets/e949ebdb-07d3-4882-9fa7-91a0c2093bec" />

On the "Server Roles", select : 

* Active Directory Domain Services
* DHCP Server
* DNS Server
* File and Storage Services

<img width="874" height="573" alt="image" src="https://github.com/user-attachments/assets/c62775cd-4f62-47a8-b3c1-19bb999a7fa7" />

On this page, click Install

<img width="882" height="565" alt="image" src="https://github.com/user-attachments/assets/c7b4167e-275b-42be-88e6-87059357c1c1" />

In the dashboard after the installation, there is a flag with an exclamation mark. We click on and select “Promote this server to a domain controller.”

We created a new forest with the domain-name formation.lab

<img width="850" height="639" alt="image" src="https://github.com/user-attachments/assets/8628e277-612e-4064-b486-37e4361318de" />

<img width="866" height="628" alt="image" src="https://github.com/user-attachments/assets/5cf36e95-35f9-4853-98eb-6806ca0fc50a" />

Now click on Install

<img width="867" height="638" alt="image" src="https://github.com/user-attachments/assets/3ce1a709-da90-444d-b221-6145debb2bf1" />

Verification : Check the installation with the commands "dcdiag" and "dcdiag /test:DNS" in the command prompt
Ce qui montre que mon domain Controller a bien été promu and the DNS run

<img width="1228" height="599" alt="image" src="https://github.com/user-attachments/assets/444e8268-936d-4e68-b861-5afe63d35582" />

<img width="927" height="650" alt="image" src="https://github.com/user-attachments/assets/da3fb972-00b2-42b9-ad6b-3983cdf16134" />

<img width="1225" height="588" alt="image" src="https://github.com/user-attachments/assets/40f89a42-85a4-491b-acea-45bb6b94742e" />

We are go to the console DHCP in tools and we refrech the server to come green 

<img width="655" height="453" alt="image" src="https://github.com/user-attachments/assets/5c5c09b5-e799-4742-ba81-c72b308ee29a" />

We are create a new scope for the client : 

<img width="937" height="194" alt="image" src="https://github.com/user-attachments/assets/c0d05d41-4b95-43a0-b370-73237b520cd0" />

<img width="580" height="245" alt="image" src="https://github.com/user-attachments/assets/e4472225-6552-4da9-8ab2-119f3b9951e4" />

<img width="609" height="492" alt="image" src="https://github.com/user-attachments/assets/afe52e38-1e2e-4308-8df0-408237de76a9" />

<img width="578" height="271" alt="image" src="https://github.com/user-attachments/assets/3d3a87e8-4162-4276-8148-f284392a37c6" />

<img width="571" height="216" alt="image" src="https://github.com/user-attachments/assets/f86c22d7-3031-47bf-89ee-84f94c2de830" />

## Managing AD with the ADUC Console

On the dashboard, click on Tools Active Directory Users and Computers.

We create a new domain-name 

<img width="916" height="592" alt="image" src="https://github.com/user-attachments/assets/8a986883-a14b-482f-af1b-e46eb5aa0e95" />

Create the 3 Organizationnal Units  : 

* Users
* Groups
* Computers

<img width="500" height="433" alt="image" src="https://github.com/user-attachments/assets/a8d04f09-3b55-4d2d-8780-848f9cfb8137" />

<img width="503" height="442" alt="image" src="https://github.com/user-attachments/assets/97a9705c-e65f-4c9d-976b-a0847ef35b0f" />

<img width="430" height="381" alt="image" src="https://github.com/user-attachments/assets/0d288a5d-a877-4059-95c8-621f22c37f60" />

We create a user with your name in the Users OU

<img width="849" height="370" alt="image" src="https://github.com/user-attachments/assets/ddf6140d-68a5-4cae-8ae1-4c7dfaf28784" />

<img width="504" height="429" alt="image" src="https://github.com/user-attachments/assets/4c5a628a-09c0-422f-b4fd-7755d4de109d" />

We also create a “students” group in the Groups OU

<img width="813" height="332" alt="image" src="https://github.com/user-attachments/assets/52996a0c-60d8-4a3f-af13-704ab87f7f85" />

<img width="492" height="424" alt="image" src="https://github.com/user-attachments/assets/c2a7dfff-caa9-4e6c-a9fb-7f1a45941ba7" />

Then, we add your user to the "students" group. 

<img width="435" height="222" alt="image" src="https://github.com/user-attachments/assets/81d4194a-4c2a-438a-86b8-84410c6de240" />

We configure the AD server as the DNS server, so we set the IP address of the Domain Controller as the Primary DNS Server

<img width="919" height="735" alt="image" src="https://github.com/user-attachments/assets/06110a6f-5766-483d-a7c7-542f9c68adec" />

Next, we open services.msc using _Windows + R_ in the standard user session, and we start the Workstation service to allow the PC to join the domain.

<img width="915" height="670" alt="image" src="https://github.com/user-attachments/assets/efd63dc3-c6e9-4638-9d7f-97f6e98e111e" />

In sysdm.cpl, click Change, and under Member of, enter the domain name.

<img width="744" height="539" alt="image" src="https://github.com/user-attachments/assets/c0350ef2-581b-4c90-bc37-676611aba45a" />

<img width="292" height="153" alt="image" src="https://github.com/user-attachments/assets/8c2fe221-2124-4d8f-9fbf-cc0e78a33657" />

In the Domain Controller, under Tools → Active Directory Users and Computers, drag the computer CLI01 into the Computers OU created earlier.

<img width="748" height="510" alt="image" src="https://github.com/user-attachments/assets/60327cd0-fe89-4e95-97a5-0e9e5e4a475c" />

Now, we can log in with the new user we created before 

<img width="616" height="277" alt="image" src="https://github.com/user-attachments/assets/a62e2ad2-9a73-498c-813b-99832052623a" />

## Domain Management

Go to Tools → Group Policy Management. Right-click on the domain and create a new GPO.

<img width="749" height="528" alt="image" src="https://github.com/user-attachments/assets/e4b6ffcb-5594-4393-b38a-b72a7fcf9a31" />

<img width="657" height="396" alt="image" src="https://github.com/user-attachments/assets/6d4e9bcf-836d-4aef-9013-22204b8dcb06" />

We configure a password policy: password complexity and minimum length

<img width="837" height="301" alt="image" src="https://github.com/user-attachments/assets/9132e27b-efbf-4052-b097-8756207ac00e" />

<img width="570" height="263" alt="image" src="https://github.com/user-attachments/assets/4353c2ac-931a-4c2e-a968-bfe7d28d7966" />

We configure NTP so the client synchronizes its time with the Domain Controller

<img width="891" height="398" alt="image" src="https://github.com/user-attachments/assets/a6082d2f-2d7b-4756-8b0a-c5a52b290806" />

<img width="693" height="423" alt="image" src="https://github.com/user-attachments/assets/872232a5-1368-4497-8f5a-2ba7c2f4996d" />

We create a restricted group for the students group so that clients are allowed to log in via RDP.

<img width="750" height="361" alt="image" src="https://github.com/user-attachments/assets/64f8f2a7-00e6-4c85-9ac9-a21cf0530c01" />

<img width="486" height="464" alt="image" src="https://github.com/user-attachments/assets/8a5e0388-cabb-4e78-b2a7-fbf72d86b6be" />

We enable RDP:
Computer Configuration → Policies → Administrative Templates → Windows Components → Remote Desktop Services → Remote Desktop Session Host → Connections → Allow users to connect remotely using Remote Desktop Services

<img width="1039" height="280" alt="image" src="https://github.com/user-attachments/assets/c2e39e1b-0b00-4445-81e6-6b4585d4c6bd" />

We allow the necessary firewall rules to authorize RDP.

<img width="701" height="359" alt="image" src="https://github.com/user-attachments/assets/62d168d9-5099-4285-a505-44624c780d2d" />

<img width="474" height="133" alt="image" src="https://github.com/user-attachments/assets/1205f455-3e7d-4b56-ab54-85dc158d87db" />

On the client, logged in as Administrator, we open CMD and force the three installed policies.

<img width="487" height="283" alt="image" src="https://github.com/user-attachments/assets/bc937e27-c851-4fb7-ad89-80ce46cea8e8" />

Verification: check if the computer tries to synchronize using w32tm
 
<img width="265" height="70" alt="image" src="https://github.com/user-attachments/assets/5988b9b5-45ec-4d70-9413-cec22b689bda" />

Verification of RDP acces

<img width="794" height="169" alt="image" src="https://github.com/user-attachments/assets/43cb1b94-6704-44db-8d82-fcc2f91e6e3a" />


#To be done in the firewall

We create a second VLAN_CLIENT for the client PC and assignit  to OPT3

<img width="993" height="174" alt="image" src="https://github.com/user-attachments/assets/f922d9d5-aa65-47f7-b7cf-d75ade6c8b3d" />

<img width="918" height="273" alt="image" src="https://github.com/user-attachments/assets/a331daec-e41f-401a-9e4e-94495b4e0ea8" />



# Issures encountered 

On local storage we tried to download the ISO but the amount of space was unavailable. We had to use the available disks as the one previously for the ZFS 

<img width="796" height="110" alt="image" src="https://github.com/user-attachments/assets/622ad968-d82d-4bd4-afa4-de20c4e1cce0" />

When the VM retarted the Network card was desactived. For this, we have search ncpa.cpl and reactivate the card
<img width="407" height="298" alt="image" src="https://github.com/user-attachments/assets/c233e93f-049e-4b75-99b0-72e99592b01b" />

We have so installed de VirtIO driver
<img width="892" height="472" alt="image" src="https://github.com/user-attachments/assets/4c575b97-e3fd-4634-8b0b-7699cf5a1044" />

The DC cannot ping 10.3.0.254.
To resolve this issue, we deleted the vmnets.30 configuration from Lab 1 and changed the VM’s network adapter to vmNet instead of migration.
We also added VLAN tag 30 for the DC and 31 for the CLI.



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
