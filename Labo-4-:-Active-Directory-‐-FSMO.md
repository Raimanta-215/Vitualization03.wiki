# Labo 4 : Active Directory - FSMO

date : 24/11/2025

group 3

Participating students :  Pierrard Marie, Macedon Raisa, SCHOONYANS Ann-Lore

## FSMO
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