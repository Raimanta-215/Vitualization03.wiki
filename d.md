## Définitions

1.  Infrastructure & Virtualisation (Proxmox & pfSense)

*  Hyperviseur (Proxmox VE) : Système bare-metal gérant les VMs ; permet l'interconnexion réseau via des Linux Bridges
*  Linux Bridge : Commutateur virtuel ; doit être configuré en "VLAN Aware" pour supporter la segmentation (tags VLAN)
*  Réseaux Dédiés : Séparation physique/logique des trafics : vmnets (VMs), mig (Migration), et san (Stockage)
*  pfSense (Pare-feu) : Assure le routage et la sécurité. L'assignation des interfaces se fait via les adresses MAC identifiées sur l'hyperviseur
*  Règle DHCP pfSense : Ne jamais activer le DHCP lors de la config CLI initiale ; le faire uniquement via l'interface Web sur le VLAN dédié
*  Configuration VLAN : Création d'une interface virtuelle (Tag 220) sur pfSense + Règle pare-feu "Pass All" pour autoriser le trafic

2. Stockage & Clustering

*  Cluster Proxmox : Regroupement de nœuds gérés centralement ; une fois créé, il est difficilement modifiable sans réinstallation
*  SAN (iSCSI) : Stockage réseau niveau bloc. Nécessite un MTU 9000 (Jumbo Frames) sur le pont réseau pour la performance
*  Stockage Partagé (LVM Shared) : Volume LVM créé sur l'iSCSI ; l'option "Shared" est impérative pour permettre la migration sans copie de disque
*  Migration à chaud (Live Migration) : Déplace la VM active (RAM) d'un nœud à l'autre sans interruption de service (le disque reste sur le SAN)
*  ZFS vs LVM : ZFS offre RAID/Compression/Intégrité (utilisé pour le boot/local) ; LVM est plus standard et léger (utilisé sur le SAN)

3. Active Directory : Théorie & Contrôleur de Domaine

*  Contrôleur de Domaine (DC) : Serveur exécutant le rôle AD DS, responsable du cycle de vie de la sécurité (Authentification & Autorisation)
*  Authentification vs Autorisation : L'authentification vérifie l'identité (via Kerberos) ; l'autorisation vérifie les accès (via les ACLs)
*  Global Catalog (GC) : Réplique partielle (lecture seule) de tous les objets de la forêt ; vital pour les recherches et les logons multi-domaines
*  Modèle Multi-Maître : Tout DC peut initier un changement qui sera répliqué aux autres (sauf pour les rôles FSMO)
*  Pilotes VirtIO (Windows) : Indispensables sur Proxmox. vioscsi pour voir le disque à l'install, NetKVM pour le réseau après l'install
*  GPO (Stratégie de groupe) : Configuration centralisée (Mots de passe, RDP, NTP) appliquée aux OUs (Unités d'Organisation)

4. Les 5 Rôles FSMO (Maîtres d'Opérations)

*  Schema Master (Forêt) : Unique maître en écriture de la structure AD (classes/attributs). Panne = Impossible de modifier le schéma
*  Domain Naming Master (Forêt) : Unique maître pour ajouter/supprimer des domaines. Panne = Création de domaine impossible
*  RID Master (Domaine) : Alloue des pools d'identifiants (RIDs) aux DC. Panne = Création d'objets échoue une fois le pool local vide
*  PDC Emulator (Domaine) : Source de temps (NTP), cible prioritaire des GPO, gère les mots de passe urgents. Panne = Dérive horaire, délai de m.à.j mot de passe
*  Infrastructure Master (Domaine) : Gère les références inter-domaines (fantômes). Panne = Groupes avec membres d'autres domaines incorrects
*  Contrainte IM : Ne pas placer l'Infrastructure Master sur un serveur GC (sauf si tous les DC sont GC) pour éviter les conflits de références

5. Procédures Critiques & SNMP

*  Transfert FSMO : Via PowerShell : Move-ADDirectoryServerOperationMasterRole -Identity <Cible> -OperationMasterRole <Role>
*  Option -Force : Utilisée uniquement pour saisir (seize) un rôle si le détenteur original est définitivement hors service
*  SNMP : Protocole de surveillance. Nécessite l'installation de l'agent snmpd sur les hôtes et sa configuration (écoute IP + communauté)
*  LibreNMS : Solution de monitoring (Stack Web Nginx/PHP/MariaDB) qui découvre l'infra via SNMP

## Résumé manip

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