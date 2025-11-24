# Labo 4 : Active Directory - FSMO

date : 24/11/2025

group 3

Participating students :  Pierrard Marie, Macedon Raisa, SCHOONYANS Ann-Lore

## FSMO

The DC in charge of the Schema master role is shutted down .

### Procedure

1. Identify the domain name of the machine that hold the FSMO.

`netdom query fsmo` will show every FSMO and emplcaements.

<img width="444" height="149" alt="image" src="https://github.com/user-attachments/assets/c9b5b89d-0de1-4669-a257-6ca4edbb721d" />

Openning ADSI in cmd `adsiedit.msc`

<img width="262" height="252" alt="image" src="https://github.com/user-attachments/assets/6cc90499-c393-40a0-8a11-f6f865592553" />

By connecting to 

<img width="472" height="454" alt="image" src="https://github.com/user-attachments/assets/f0c2b08a-a658-4e4b-ad2e-43d4e50a5ee5" />

<img width="664" height="190" alt="image" src="https://github.com/user-attachments/assets/265b2dc2-a854-4b0c-97e7-1563b09d4a80" />

<img width="681" height="304" alt="image" src="https://github.com/user-attachments/assets/6a2274f2-ae34-4a63-b8d5-b4280d3e6d63" />





## Domain Naming Master
## RID Master
## PDC Emulator
## Infrastructure Master
## Failover

## Questions

1.What are the impacts of each FSMO role crashing?

The Domain Naming Master controls domain creation, and its failure blocks any new domain from joining the forest. 

The Schema Master manages schema updates, and its failure prevents any modification to the Active Directory schema. 

The RID Master provides RID numbers to domain controllers, and its failure stops new objects from being created once the local RID pools run out. 

The PDC Emulator handles time synchronization, password changes, and several critical authentication processes, and its failure causes login issues, GPO problems, and time drift in the domain. 

The Infrastructure Master updates cross-domain group information, and its failure produces outdated group memberships in multi-domain environments.


2. What strategies could you put in place to minimize these impacts in an organization?

To reduce these impacts, we can deploy several domain controllers to ensure redundancy. The admin create regular system state backups to recover quickly after a failure. The monitoring tools detect replication errors and alert the team when a domain controller becomes unhealthy. We places the PDC Emulator on a highly reliable server to avoid major authentication problems. We prepare clear procedures to transfer or seize FSMO roles when a server becomes unavailable. The admin also avoid placing the Infrastructure Master on a Global Catalog server unless all domain controllers are configured as Global Catalogs.