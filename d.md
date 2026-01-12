## résumé manip

SAN

Pour pouvoir ajouter un SAN : Storage > ADD > ISCSI
Ensuite, Linux bridge, lui mettre une ip et il faut lié à une interface dédié au stockage (ex : ens21), ensuite aller dans MTU et mettre à 9000
- Go sur datacenter >  Storage > add > ISCSI, donner un ID qui est souvent le Target et dans le Target ya le drop menu et prendre celui du groupe
- Créer un LVM Storage, DATACENTER > Storage > add > LVM, donner un nom, on choisi l’id du iscsi qu’on vient de créer, volume groupe avec le numéro de votre groupe, shared on coche (si pas cocher le cluster ne fonctionne pas). 

MIGRATION

- Vérifier qu’on a 2 vm débina qui peuvent se ping 
- Clique droit sur la vm à migrer 
- Dans la boite de dialogue choisir l’hyp sur lequel on veut migrer la vm 
- Choisir un Storage ici pour nous LVM
- Durant la migration faire des pings de la vm non migré vers la migré et observer une perte de quelques paquets mais les ping reviennent à la fin.

MIGRER UN FSMO -> RID,PDC

- Installer un window server et Config une ip statique
- Installer role AD DS
- Promouvoir le serveur en tant que contrôleur de domaine. 
- Migration : ouvrir le shell d’un contrôleur de domaine et taper la commande : 
Move-ADDirectoryServerOperationMasterRole -Identity <NomDuNouveauServeur> -OperationMasterRole RIDMaster
- Confirmer avec Y ou yes 
- Vérifier avec la commande : 
Get-ADDomainController -Identity <NouveauServeur> | Select-Object OperationMasterRoles