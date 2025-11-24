# Labo 4 : Active Directory - FSMO

date : 24/11/2025

group 3

Participating students :  Pierrard Marie, Macedon Raisa, SCHOONYANS Ann-Lore

## FSMO

The DC in charge of the Schema master role is shutted down .

### Questions
• What do you see?

There will be an error message showing that it could not make a new attribute.

• Why can't schema changes be made?

It has a conflict preventions on the data base (the Schema). If two admin try to define a new attribute, it can corrupt the data base structure. While the admin is offline, the validation cannot be done and in order to prtect the integrity of the Active Directory, so the writing is blocked.

### Procedure

1. Identify the domain name of the machine that hold the FSMO.

`netdom query fsmo` will show every FSMO and emplcaements.

<img width="444" height="149" alt="image" src="https://github.com/user-attachments/assets/c9b5b89d-0de1-4669-a257-6ca4edbb721d" />

2. Openning ADSI in cmd `adsiedit.msc`

<img width="262" height="252" alt="image" src="https://github.com/user-attachments/assets/6cc90499-c393-40a0-8a11-f6f865592553" />

By connecting to the Schema master 

<img width="472" height="454" alt="image" src="https://github.com/user-attachments/assets/f0c2b08a-a658-4e4b-ad2e-43d4e50a5ee5" />

<img width="664" height="190" alt="image" src="https://github.com/user-attachments/assets/265b2dc2-a854-4b0c-97e7-1563b09d4a80" />

We will comlete with dummy data.

<img width="499" height="433" alt="image" src="https://github.com/user-attachments/assets/a2479989-fb95-4aec-bea0-58cf261965b5" />

3. The error will show that the DC in enable to create the new attribute.

<img width="429" height="217" alt="image" src="https://github.com/user-attachments/assets/6a7eab83-52e5-4f63-8312-b7e666981098" />



## Domain Naming Master

<img width="747" height="567" alt="image" src="https://github.com/user-attachments/assets/03b9e8cb-da7d-4934-8806-4fa627678d03" />

### Questions
• What do you see?
• Why does the creation of the new domain fail?
• Write down the steps and results observed.

## RID Master

<img width="593" height="471" alt="image" src="https://github.com/user-attachments/assets/15900b81-9d6e-437b-95ae-81eda0a8b81b" />

<img width="307" height="416" alt="image" src="https://github.com/user-attachments/assets/ac7d190a-7e44-40c8-83cf-3d97c7de9c8e" />

<img width="304" height="416" alt="image" src="https://github.com/user-attachments/assets/d53d3163-3448-4d3d-9771-67c2d4854ca7" />



### Questions
• What do you see?
• Why might new users fail to create?
• Write down the steps and results observed



## PDC Emulator

Here we will simulate the shutdown by disconnecting the DC of the network.

<img width="681" height="304" alt="image" src="https://github.com/user-attachments/assets/6a2274f2-ae34-4a63-b8d5-b4280d3e6d63" />

<img width="325" height="188" alt="image" src="https://github.com/user-attachments/assets/314d483c-d927-439d-934e-921738859540" />

<img width="338" height="400" alt="image" src="https://github.com/user-attachments/assets/5cdb7e9f-3988-46ac-9e0d-8029bb7f4eb5" />

<img width="462" height="395" alt="image" src="https://github.com/user-attachments/assets/4eaf6b45-20fd-4e32-8766-ea6472641e13" />





### Questions
• What do you see?
• Why might password changes fail?
• Write down the steps and results observed.


## Infrastructure Master

### Questions
• What do you see?
• Why might references to moved objects not be updated correctly?
• Write down the steps and results observed

## Failover

### Questions

1.What are the impacts of each FSMO role crashing?

The Domain Naming Master controls domain creation, and its failure blocks any new domain from joining the forest. 

The Schema Master manages schema updates, and its failure prevents any modification to the Active Directory schema. 

The RID Master provides RID numbers to domain controllers, and its failure stops new objects from being created once the local RID pools run out. 

The PDC Emulator handles time synchronization, password changes, and several critical authentication processes, and its failure causes login issues, GPO problems, and time drift in the domain. 

The Infrastructure Master updates cross-domain group information, and its failure produces outdated group memberships in multi-domain environments.


2. What strategies could you put in place to minimize these impacts in an organization?

To reduce these impacts, we can deploy several domain controllers to ensure redundancy. The admin create regular system state backups to recover quickly after a failure. The monitoring tools detect replication errors and alert the team when a domain controller becomes unhealthy. We places the PDC Emulator on a highly reliable server to avoid major authentication problems. We prepare clear procedures to transfer or seize FSMO roles when a server becomes unavailable. The admin also avoid placing the Infrastructure Master on a Global Catalog server unless all domain controllers are configured as Global Catalogs.