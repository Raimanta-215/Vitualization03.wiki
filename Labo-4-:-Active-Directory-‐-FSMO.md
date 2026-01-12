# Labo 4 : Active Directory - FSMO

date : 24/11/2025

group 3

Participating students :  Pierrard Marie, Macedon Raisa, SCHOONYANS Ann-Lore


## Prerequisite

The second AD is part of a domain under the fort .

<img width="688" height="410" alt="image" src="https://github.com/user-attachments/assets/9ffa2651-1a20-44b2-bb7d-069b167cadd8" />

## [FSMO](https://www.it-connect.fr/chapitres/les-cinq-roles-fsmo/)

The DC in charge of the Schema master role is shutted down .

**ISSUES**

the internet connexion may fail due to missing virtio pilot.

<img width="367" height="537" alt="image" src="https://github.com/user-attachments/assets/1271f2ea-eae0-42a4-bfec-1d8b6aa82e66" />

Update it by choosing the right folder from the virtio disk.

<img width="555" height="238" alt="image" src="https://github.com/user-attachments/assets/477fd9be-6cdb-4d32-a22c-3424fef5949e" />


### Questions
• What do you see?

There will be an error message showing that it could not make a new attribute.

• Why can't schema changes be made?

It has a conflict preventions on the data base (the Schema). If two admin try to define a new attribute, it can corrupt the data base structure. While the admin is offline, the validation cannot be done and in order to prtect the integrity of the Active Directory, so the writing is blocked.


### Procedure

1. Identify the domain name of the machine that hold the FSMO.

`netdom query fsmo` will show every FSMO and emplcaements.

<img width="652" height="203" alt="image" src="https://github.com/user-attachments/assets/2f1f60e2-a43f-43d9-8478-e9a6aefcf095" />

2. Openning ADSI in cmd `adsiedit.msc`

<img width="262" height="252" alt="image" src="https://github.com/user-attachments/assets/6cc90499-c393-40a0-8a11-f6f865592553" />

By connecting to the Schema master 

<img width="596" height="620" alt="image" src="https://github.com/user-attachments/assets/ee6356dd-337f-412e-8443-9bd99f0768f8" />

<img width="664" height="190" alt="image" src="https://github.com/user-attachments/assets/265b2dc2-a854-4b0c-97e7-1563b09d4a80" />



3. The error will show that the DC in enable to create the new Object.
It appears because the only one to have rights to the Schema master is the first server as showed earlier. The access to the system strcuture is available in only read mode.


<img width="638" height="239" alt="image" src="https://github.com/user-attachments/assets/50d49f17-732f-4093-a6d5-3bb5c8396100" />



## [Domain Naming Master](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/85d74800-b62d-48ad-84f5-ed2dec749485)

### Questions
• What do you see?

Adding a new domain will show an error that the server is unavailable.

• Why does the creation of the new domain fail?

The Domain Naming Master will ensure that in the forest, the domain name does not repete its self, it ensures unicity. Without connectivity, it is impossible to make changes on the forest structure.

• Write down the steps and results observed.

By using the Active Directory Domain and Trust we will add an [UPN](https://woshub.com/configure-userprincipalname-upn-suffixes-active-directory/) (UserPrincipalName) suffixe, using the same role as for domain creation.

<img width="747" height="567" alt="image" src="https://github.com/user-attachments/assets/03b9e8cb-da7d-4934-8806-4fa627678d03" />

<img width="648" height="229" alt="image" src="https://github.com/user-attachments/assets/1309e277-3b85-487c-a369-49ff25bcbd3a" />

An arror occures because the Domain Naming Master is still in charge of the first server and it is impossible for the second one to take rights.

## [RID Master](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/d142a27c-65fb-49c9-9e4b-6ede5f226c8a)


### Questions
• What do you see?

When attempting to create a new user in the target domain while the RID Master is offline, the Active directory users and computers is crashing. The domain controller is unreachable.

• Why might new users fail to create?

The creation of new security principals (like users or groups) requires the allocation of a unique Relative ID (RID) from the RID Master. Since the Domain Controller holding the RID Master role is offline (disconnected), the management console cannot contact it to request a new RID or validate the creation.

• Write down the steps and results observed

<img width="526" height="120" alt="image" src="https://github.com/user-attachments/assets/b21b9e46-1e3c-4115-a8c2-b32fa221896b" />

Changing the domain to simulate two AD for the same domain.

Now we have access to the user on this domain.

<img width="664" height="276" alt="image" src="https://github.com/user-attachments/assets/87f41f46-d0f8-4175-af8e-3bc5e58ef24a" />

Now we simulate a failure on the first AD. 

<img width="213" height="66" alt="image" src="https://github.com/user-attachments/assets/52232a3c-5ad9-43f1-846b-47fc30b91048" />

We can see that the software has difficulties and tend to fail any action.As the second AC is not allowed to write on the Rid master.

Even though each server has its own Rid Master, their are specific for a specific domain.

<img width="473" height="194" alt="image" src="https://github.com/user-attachments/assets/5d5cdd75-f947-4a80-8062-65f67d210af8" />



## [PDC Emulator](https://windowstechno.com/primary-domain-controllerpdc-emulator/)

### Questions
• What do you see?

The password can not be changed. The user might not be able to connect with the new password.

• Why might password changes fail?

There is no instant failure displayed. However, if there are changes made while the server is offline, updates are not possible in the whole network. 

• Write down the steps and results observed.

1. Here we will simulate the shutdown by disconnecting the DC of the network.

<img width="681" height="304" alt="image" src="https://github.com/user-attachments/assets/6a2274f2-ae34-4a63-b8d5-b4280d3e6d63" />

2. We will change the password of an user.

<img width="325" height="188" alt="image" src="https://github.com/user-attachments/assets/314d483c-d927-439d-934e-921738859540" />

<img width="629" height="234" alt="image" src="https://github.com/user-attachments/assets/38c2b07f-44fc-4064-b00c-f16891ddd3dc" />


3. While trying to connect on the user, it will show that the password is not correct, and could maybe still connect with the old password stored in the local memory.



## [Infrastructure Master](https://windowstechno.com/infrastructure-master-im/)

### Questions
• What do you see?
• Why might references to moved objects not be updated correctly?
• Write down the steps and results observed

Back to the second domain of the fort, we tray to make a new group.

<img width="625" height="591" alt="image" src="https://github.com/user-attachments/assets/eafd278c-bdbe-40ed-9299-8f62bd7f44ee" />

In this groupe we will try to add an user from the other domain. When searching there is no result if the connexion is cut.

<img width="985" height="747" alt="image" src="https://github.com/user-attachments/assets/cd7c8fd9-bcc8-4d90-9f15-1a923a015e69" />



## Failover

### Questions

1.What are the impacts of each FSMO role crashing?

FSMO Role | Test Performed | Observation / Error Message | Explanation
-- | -- | -- | --
Schema Master | Attempted to create a new attribute in ADSI Edit. | Error: "The current user cannot create any objects... due to security/other constraints." | The Schema partition is read-only because the Schema Master is unreachable.
Domain Naming Master | Attempted to add a new UPN Suffix in Domains and Trusts. | Error: "Windows cannot update the UPN suffixes... The RPC server is unavailable." | Adding domain-wide identifiers requires validation from the Naming Master, which is offline.
RID Master | Attempted to create a new User in ADUC. | The "New > User" option is missing or the operation fails. | The DC cannot allocate a new Security ID (RID) without contacting the RID Master.
PDC Emulator | Attempted to reset a user password. | Error: "The server is not operational" or console freeze/crash. | Password updates are prioritized to the PDC. Without it, immediate updates fail.
Infrastructure Master | Attempted to add a user from Parent Domain to a Group in Child Domain. | Error during "Check Names": Server unavailable / Authentication failure. | The Infrastructure Master cannot contact the foreign domain to create the phantom reference (link) for the user.




2. What strategies could you put in place to minimize these impacts in an organization?

To reduce these impacts, we can deploy several domain controllers to ensure redundancy. The admin create regular system state backups to recover quickly after a failure. The monitoring tools detect replication errors and alert the team when a domain controller becomes unhealthy. We places the PDC Emulator on a highly reliable server to avoid major authentication problems. We prepare clear procedures to transfer or seize FSMO roles when a server becomes unavailable. 

You first have to login in as the FORMATION\Administator to have to rights 

1. RID, PDC, and Infrastructure Masters:

   Must change the domain on the one who failed.

<img width="412" height="170" alt="image" src="https://github.com/user-attachments/assets/fd884b22-2c2d-442f-ae08-50de10035b19" />

<img width="812" height="366" alt="image" src="https://github.com/user-attachments/assets/1d7af516-5825-4436-b0e9-50942748f429" />




    Open Active Directory Users and Computers.
    Right-click the domain name > Operations Masters.

<img width="384" height="270" alt="image" src="https://github.com/user-attachments/assets/668cfe1c-8ed3-4c49-8500-9f05c419f33d" />

    Go through each tab (RID, PDC, Infrastructure) and click Change.

**ISSUES**

Issue happenened when still connected to TEST\Administrator.
Have to switch to FORMATION\Administrator to get the rights.

<img width="969" height="591" alt="image" src="https://github.com/user-attachments/assets/30045449-1af5-4a4e-9e6b-fa0e504126e4" />



2. Domain Naming Master:

Open CLI on the second server Test and seize the FSMO from the first server that failed.

<img width="1152" height="302" alt="image" src="https://github.com/user-attachments/assets/feb55839-e939-4160-b8e0-a28975bd6b67" />

3. Schema Master (Complex):

    Run regsvr32 schmmgmt.dll in CMD to register the DLL.

    Open MMC (mmc.exe) and add the Active Directory Schema snap-in.

    Right-click "Active Directory Schema" > Operations Masters.

    Click Change.