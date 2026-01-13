### 1: Ajouter un hote à un cluster, Schéma

<img width="1235" height="1320" alt="image" src="https://github.com/user-attachments/assets/d97801de-b00e-4c48-b970-c50d4d2848e7" />

Hyp0301 et hyp0302 -> root mdp test -> linux

<img width="1435" height="688" alt="image" src="https://github.com/user-attachments/assets/7e0e0642-fdfe-4f81-a7aa-e5e1da0421fd" />

<img width="1179" height="586" alt="image" src="https://github.com/user-attachments/assets/c1220dac-76ba-449f-aadd-42b590ffc2d1" />

CONFIG POUR LE HYP0302
qu'il soit config ip 
LVM actif
connexion linux bridge 

<img width="1434" height="354" alt="image" src="https://github.com/user-attachments/assets/a7396763-50f8-4576-ac9b-41f9d5081029" />



### 2:C'est quoi le PDC et comment changer de DC, qu'est ce qu'il fait s'il est KO

Primary domain controleur
c'est un role FSMO d'active directory, 

<img width="1089" height="694" alt="image" src="https://github.com/user-attachments/assets/36cf2695-24d1-4f24-84a6-52d1e8fbbe40" />

<img width="327" height="329" alt="image" src="https://github.com/user-attachments/assets/4fb61f9d-7999-4a5b-8a19-e3d9ddd6211a" />

<img width="347" height="238" alt="image" src="https://github.com/user-attachments/assets/aec0bd10-ad28-4b13-9926-0e850341a2c1" />


Il joue un rôle clé pour :

* Authentification des utilisateurs
* Synchronisation de l’heure
* Gestion des mots de passe
* Compatibilité avec anciens systèmes

### 3: modifier policies d'un password

* Aller dans le console
* Server Manager > Tools > Group Policy Management

<img width="415" height="552" alt="image" src="https://github.com/user-attachments/assets/cef117ec-8026-461f-991f-03af15e0d574" />

* Soit 1 : modifier Default Domain policy (clique droit et édit)
<img width="317" height="432" alt="image" src="https://github.com/user-attachments/assets/d8baf977-8bff-48b1-bcec-e20e6e8247e1" />

* Soit 2 : Créer un nouveau GPO lié au Domaine
* Pour le chemin d’accès, —> Computer Config > Policies > Windobe Settings > Security settings > Account policies > Password Policies

<img width="642" height="468" alt="image" src="https://github.com/user-attachments/assets/efcaf58d-c365-4816-b6e8-a08ff0fbc255" />

* Et là on peut modifier les perms sur les mots de passe etc…

Pour verifier on crée un nouveau computer car c'est à lui qu'on a changé les règles

<img width="703" height="481" alt="image" src="https://github.com/user-attachments/assets/962590b7-825c-4984-8ad6-3556ee995f7e" />

erreur pcq règles pas respéctés

<img width="511" height="335" alt="image" src="https://github.com/user-attachments/assets/258647af-ff2f-4206-b9d3-63c2f889b0c7" />


### 4: crée San, cluster et Vlan

Simplement créer une VLAN
<img width="1311" height="715" alt="image" src="https://github.com/user-attachments/assets/82f2f5dc-4ab4-4148-bcd8-d5e4c457168e" />

* Aller dans Interface > Assignement > Vlan

* Cliquer sur ADD, choisir interface parent et ID
* Go interface Assignment pour qu’il devienne OPTx
<img width="845" height="329" alt="image" src="https://github.com/user-attachments/assets/addd3c84-06d1-45ef-be58-3eecc1a957e5" />

* Activer et mettre une ip statique
<img width="890" height="814" alt="image" src="https://github.com/user-attachments/assets/16c596a4-0d17-44fe-89b6-2f60af5c8aae" />

<img width="953" height="442" alt="image" src="https://github.com/user-attachments/assets/7bef46bb-80a5-41e0-86a7-4f721fa98ed2" />

* Dans le firewall > rules mettre un pass all sinon pas de communication
* S’assurer que sur le pont bridge de NMS, vlan Aware est actif
* Lors de la création de la vm Libre NMS, mettre le tag de la vlan dans l’onglet correspondant

### 5: AD, ajouter un DC
DEJA un nouveau domain controller = nouvelle vm avec
* il faut une IP statique
<img width="547" height="387" alt="image" src="https://github.com/user-attachments/assets/92cc0c60-9d32-4056-ab85-bd3313eeadc9" />

<img width="525" height="438" alt="image" src="https://github.com/user-attachments/assets/8f4b6546-8189-46c7-9d1b-f1047da46d8c" />


<img width="930" height="1240" alt="image" src="https://github.com/user-attachments/assets/874b10c3-3bb4-4b5b-8b02-53f38de6e04b" />

+ rajouter machine dans domaine formation.lab

<img width="1562" height="988" alt="image" src="https://github.com/user-attachments/assets/b5612bee-7068-45d2-b1ff-d944cbd4cc26" />
<img width="681" height="124" alt="image" src="https://github.com/user-attachments/assets/95c67f0e-cf90-4b40-8e63-e69c754fa145" />
<img width="1436" height="840" alt="image" src="https://github.com/user-attachments/assets/d64748c1-ec5f-4c6d-977f-1500b59db347" />
sur domaine ecrire formation.lab

* Mettre le DNS pour l'autre DC si tu join un domaine
addresse DNS = l'autre serveur pour pouvoir rejoindre le domaine


* que tu dois mettre les roles

<img width="295" height="203" alt="image" src="https://github.com/user-attachments/assets/af230438-8fb2-466b-a05f-24f0aeb923bb" />

<img width="641" height="459" alt="image" src="https://github.com/user-attachments/assets/4ed58e83-5f43-49b2-b8a8-5b33ab64263f" />

roles = active directory, dns et dhcp


--> deployer le serveur comme deuxieme DC dans le meme domaine 

<img width="1216" height="802" alt="image" src="https://github.com/user-attachments/assets/c5476b29-0fc9-4fc8-b05a-72881dd96ad2" />


* en question supp elle m'a demandé si y avait des contraintes et donc faut parler des versions qui doivent être égale ou supérieure à celle définie pour la forêt


6: Qu'est ce que c'est la SAN

Storage Area Network. Un réseau dédié à haute vitesse qui connecte les serveurs aux dispositifs de stockage, offrant un accès au niveau des blocs.

7: LVM --> logicial volume manager, un outil de gestion de partitions sous linux qui offre plus de flexibilité que le partitionnement traditionnel 

cluster --> groupe hyperviseur connecté fonctionnant comme une seule entite pour offrir la haute disponibilité, l'équillibrage de charge et gestion centraliser

8: Changer le RID de serveur + expliquer son utilité

RID master --> sert a attribuer des id uniques aux objects du domaine
utilisateur, groupe, ordi

chaque object AD possède un SID = SID du domaine + RID
 
Sans RID, on ne peut plus créer de nouveaux objets dans le domaine.

Le RID Master :

* Distribue des plages de RID aux autres DC
* Garantit l’unicité des SID dans le domaine
* Évite les conflits d’identifiants

qu'un seul RID par domaine

si le DC fonctionne --> fait un transfert
Ouvrir Utilisateurs et ordinateurs Active Directory

* Clic droit sur le domaine
* Maîtres d’opérations
* Onglet RID
* Cliquer sur Modifier

Si le DC est KO --> Forcer(Seize)
uniquement si il est définitivement HS


9: Créé un iscsi storage + LVM


### 10: libre nms 

comme pour la question créer une VLAN 
puis créer une règle qui bloque le trafic tcp
<img width="929" height="786" alt="image" src="https://github.com/user-attachments/assets/7f1a92a0-fd1e-4c2d-974d-54687519252b" />

activer les règles pour SNMP 

<img width="692" height="852" alt="image" src="https://github.com/user-attachments/assets/63123edb-e7e0-45a0-b612-855c9db7e652" />

Pour voir le site de libren monitoring -> sur une VM ouvrir google et mettre https://10.3.0.53:8000 !!! c'est l'ip de la VM103 où est lancé dans docker le programme librenms

<img width="876" height="597" alt="image" src="https://github.com/user-attachments/assets/3e5fda8f-8732-4498-a751-2cfe18f7daa7" />

<img width="526" height="539" alt="image" src="https://github.com/user-attachments/assets/ff0883f8-49a3-41b7-bcda-bc34ce273826" />
 DANS HOSTNAME faut mettre l'ip de la machine à surveiller


