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

# Issures encountered 



### Questions 

1. What does the acronym "fsmo" stand for in this course? Briefly explain the
associated concept.

The acronyme "FSMO" stands for Flexible Single Master Operations which designes specialised roles given to an only domain controller. He has to manage specific operations to avoid collisions. We can count 5 roles on two levels. 
  - Forest level :  Schema master, Domain naming master
  - Domain level : RID master, PDC emulator and Infrastructure master

2. What is a GPO? What is it for?


 
