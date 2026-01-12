## résumé manip

### SAN

Pour pouvoir ajouter un SAN : Storage > ADD > ISCSI
Ensuite, Linux bridge, lui mettre une ip et il faut lié à une interface dédié au stockage (ex : ens21), ensuite aller dans MTU et mettre à 9000
- Go sur datacenter >  Storage > add > ISCSI, donner un ID qui est souvent le Target et dans le Target ya le drop menu et prendre celui du groupe
- Créer un LVM Storage, DATACENTER > Storage > add > LVM, donner un nom, on choisi l’id du iscsi qu’on vient de créer, volume groupe avec le numéro de votre groupe, shared on coche (si pas cocher le cluster ne fonctionne pas). 

### MIGRATION

- Vérifier qu’on a 2 vm débina qui peuvent se ping 
- Clique droit sur la vm à migrer 
- Dans la boite de dialogue choisir l’hyp sur lequel on veut migrer la vm 
- Choisir un Storage ici pour nous LVM
- Durant la migration faire des pings de la vm non migré vers la migré et observer une perte de quelques paquets mais les ping reviennent à la fin.

### MIGRER UN FSMO -> RID,PDC

- Installer un window server et Config une ip statique
- Installer role AD DS
- Promouvoir le serveur en tant que contrôleur de domaine. 
- Migration : ouvrir le shell d’un contrôleur de domaine et taper la commande : 
Move-ADDirectoryServerOperationMasterRole -Identity <NomDuNouveauServeur> -OperationMasterRole RIDMaster
- Confirmer avec Y ou yes 
- Vérifier avec la commande : 
Get-ADDomainController -Identity <NouveauServeur> | Select-Object OperationMasterRoles

### CLUSTER
 
- Créer forcément un second hyps
- Lui donner la bonne ip et le bon FQDN
- Identifier et créer la connexion entre les 2 hyps, noter les 2 MAC et 2 IP
- Vérifier que les bridges sont bien connecté entre eux afin d’être que le clustering fonctionnera bien 
- Aller dans datacenter (hyps1) > cluster > join information, et copier le code d’information
- Aller dans le datacenter (hyps2) > cluster > join cluster et coller le code d’information de hyps1


### MIGRER PDC

Comme pour le RID Master, on doit au préalable, installer un windows server et Config une ip statique, installer le rôle AD DS, et promouvoir le serveur en tant que contrôleur de domaine. 

- Ouvrir un powershell sur le DC et taper la commande : 
Move-ADDirectoryServerOperationMasterRole -Identity <TargetServer> -OperationMasterRole PDCEmulator
- Accepter avec YES ou Y 
- Pour confirmer le transfert vérifier avec la commande : 
Get-ADDomainController -Identity <TargetServer> | Select-Object OperationMasterRoles
- Si le processus ne marche pas rajouter -Force au transfert 

A quoi il sert et il se passe quoi une fois down : 
- Gère les mots de passes urgent et le temps(NPC), gère le verrouillage des comptes,etc…
- Si il vient à être down, Synchro du temps plus correct, si on change un mot de passe, Sur un autre DC, le PDC le mettra pas à jour donc si il tente de se connecter sur un 3 ème DC, le mdp sera pas reconnu 


### VLAN POUR LIBRENMS SUR FIREWALL

Simplement créer une VLAN 
- Aller dans Interface > Assignement > Vlan 
- Cliquer sur ADD, choisir interface parent et ID 
- Go interface Assignment pour qu’il devienne OPTx
- Activer et mettre une ip statique
- Dans le firewall > rules mettre un pass all sinon pas de communication 

- S’assurer que sur le pont bridge de NMS, vlan Aware est actif 
- Lors de la création de la vm Libre NMS, mettre le tag de la vlan dans l’onglet correspondant 

### GPM

- Aller dans le console
- Server Manager > Tools > Group Policy Management
- Soit 1 : modifier Default Domain policy (clique droit et édit)
- Soit 2 : Créer un nouveau GPO lié au Domaine 
- Pour le chemin d’accès, —> Computer Config > Policies > Windobe Settings > Security settings > Account policies > Password Policies 
- Et là on peut modifier les perms sur les mots de passe etc…