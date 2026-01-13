1: Ajouter un hote à un cluster, Schéma

<img width="1235" height="1320" alt="image" src="https://github.com/user-attachments/assets/d97801de-b00e-4c48-b970-c50d4d2848e7" />

Hyp0301 et hyp0302 -> root mdp test -> linux

<img width="1435" height="688" alt="image" src="https://github.com/user-attachments/assets/7e0e0642-fdfe-4f81-a7aa-e5e1da0421fd" />

<img width="1179" height="586" alt="image" src="https://github.com/user-attachments/assets/c1220dac-76ba-449f-aadd-42b590ffc2d1" />

CONFIG POUR LE HYP0302
qu'il soit config ip 
connexion linux bridge 

<img width="1434" height="354" alt="image" src="https://github.com/user-attachments/assets/a7396763-50f8-4576-ac9b-41f9d5081029" />



2:C'est quoi le PDC et comment changer de DC, qu'est ce qu'il fait s'il est KO

Primary domain controleur
c'est un role FSMO d'active directory, 

Il joue un rôle clé pour :

* Authentification des utilisateurs
* Synchronisation de l’heure
* Gestion des mots de passe
* Compatibilité avec anciens systèmes

3: modifier policies d'un password

* Aller dans le console
* Server Manager > Tools > Group Policy Management
* Soit 1 : modifier Default Domain policy (clique droit et édit)
* Soit 2 : Créer un nouveau GPO lié au Domaine
* Pour le chemin d’accès, —> Computer Config > Policies > Windobe Settings > Security settings > Account policies > Password Policies
* Et là on peut modifier les perms sur les mots de passe etc…

4: crée San, cluster et Vlan

Simplement créer une VLAN

* Aller dans Interface > Assignement > Vlan
* Cliquer sur ADD, choisir interface parent et ID
* Go interface Assignment pour qu’il devienne OPTx
* Activer et mettre une ip statique
* Dans le firewall > rules mettre un pass all sinon pas de communication
* S’assurer que sur le pont bridge de NMS, vlan Aware est actif
* Lors de la création de la vm Libre NMS, mettre le tag de la vlan dans l’onglet correspondant

5: AD, ajouter un DC

* il faut une IP statique
* que tu dois mettre les roles
* Mettre le DNS pour l'autre DC si tu join un domaine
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


10: transférer le rôle PDC + à quoi il sert



11: libre nms 