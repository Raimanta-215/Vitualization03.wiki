# Accès AD

## 1. Vérification des permissions de Partage (Share)
Le partage est la première barrière réseau. Si le partage est en "Lecture seule", personne ne pourra écrire, même avec des droits NTFS complets.

1.  Ouvrez l'**Explorateur de fichiers** sur le serveur.
2.  Faites un clic droit sur le dossier racine : `C:\shared`.
3.  Sélectionnez **Propriétés** > Onglet **Partage**.
4.  Cliquez sur **Partage avancé** puis sur le bouton **Autorisations**.
5.  **Action :** Notez les droits accordés au groupe (souvent "Tout le monde" ou "Utilisateurs du domaine").

## 2. Vérification des permissions NTFS (Sécurité)
Ces permissions sont cumulatives et s'appliquent directement au dossier spécifique.

1.  Entrez dans `C:\shared`.
2.  Faites un clic droit sur le sous-dossier `prépa labo`.
3.  Sélectionnez **Propriétés** > Onglet **Sécurité**.
4.  **Action :** Identifiez si les utilisateurs  ou leurs groupes sont listés.

## 3. Utilisation de l'onglet "Accès effectif" (Méthode rapide)
C'est la méthode la plus fiable pour avoir la réponse directe sans calcul manuel.

1.  Dans les **Propriétés** de `prépa labo` > Onglet **Sécurité**, cliquez sur **Avancé**.
2.  Allez sur l'onglet **Accès effectif**.
3.  Cliquez sur **Sélectionner un utilisateur**.
4.  Tapez le nom de l'utilisateur  et validez.
5.  Cliquez sur **Afficher l'accès effectif**.
6.  **Action :** Regardez si les cases "Lecture" et "Écriture" sont cochées en vert.



## 4. Rappel de la règle de calcul
Pour chaque utilisateur, le droit final est le résultat le plus restrictif entre les deux couches :
* **Droit Final = (Permission Partage) ET (Permission NTFS)**

| Partage | NTFS | Résultat Final |
| :--- | :--- | :--- |
| Lecture | Lecture/Écriture | **Lecture seule** |
| Modification | Lecture | **Lecture seule** |
| Modification | Lecture/Écriture | **Lecture + Écriture** |

---
**Note :** Si un utilisateur appartient à un groupe qui a "Refuser" (Deny), ce droit l'emporte sur toutes les autres autorisations.

# Chemin DFS

## 2. Réponse à la Question

Le partage `\\DC\cours` est publié sous le chemin DFS (UNC) suivant :
**`\\local\cours`**

---

## 3. Étapes de Vérification (Procédure)

Pour trouver ou confirmer cette réponse sur la machine virtuelle, suivez ces étapes :

### Étape 1 : Accès aux outils d'administration
1. Connectez-vous sur le serveur **DC1** avec le compte `Administrator`.
2. Ouvrez le **Server Manager** (Gestionnaire de serveur).
3. Allez dans le menu **Tools** (Outils) en haut à droite.
4. Sélectionnez **DFS Management** (Gestion du système de fichiers distribués).

### Étape 2 : Consultation de l'Espace de Noms (Namespace)
1. Dans la console DFS, développez l'arborescence : `Namespaces` -> `\\local\cours`.
2. Cliquez sur le dossier nommé **cours**.
3. Dans l'onglet **Folder Targets** (Cibles du dossier) en bas, vous verrez que ce chemin virtuel pointe directement vers le serveur physique : `\\DC\cours`.

### Étape 3 : Test de connectivité UNC
1. Ouvrez un explorateur de fichiers (Win + E).
2. Dans la barre d'adresse, tapez le chemin logique : `\\local\cours`.
3. Validez : vous devez accéder au contenu du dossier situé physiquement sur DC.

---

## 4. Concepts Clés
- **Abstraction :** Le chemin DFS permet aux utilisateurs d'accéder aux fichiers via le nom du domaine (`\\local`) au lieu du nom spécifique d'un serveur (`\\DC`).
- **Haute Disponibilité :** Si le partage était répliqué sur un autre serveur (ex: DC2), le chemin UNC resterait identique pour l'utilisateur final.

# GPO

## 2. Méthode (Outil RSOP)

Pour déterminer si un utilisateur peut effectuer une action et quel GPO l'y autorise ou l'en empêche, utilisez la console de simulation de stratégie :

1. Sur **DC1**, ouvrez la console **Group Policy Management** (Gestion des stratégies de groupe).
2. Faites un clic droit sur **Group Policy Results** (Résultats de stratégie de groupe) en bas de la liste, puis choisissez **Group Policy Results Wizard**.
3. 
   * Sélectionnez l'ordinateur **L01**.
   * Sélectionnez l'utilisateur **User**.
4. 
   * Sélectionnez l'ordinateur **D02**.
   * Sélectionnez l'utilisateur **User2**.
5. Une fois le rapport généré, allez dans l'onglet **Settings** (Paramètres).

---

## 3. Emplacement des paramètres à vérifier

### Question 3 : Utilisation de la caméra
* **Chemin :** Computer Configuration > Policies > Administrative Templates > Camera.
* **Vérification :** Cherchez le paramètre "Allow Use of Camera".
* **Réponse attendue :** * État : **Peut** ou **Ne peut pas**.
  * GPO : Notez le nom affiché dans la colonne "Winning GPO".

### Question 4 : Accès aux clés USB (Removable Storage)
* **Chemin :** User Configuration > Policies > Administrative Templates > System > Removable Storage Access.
* **Vérification :** Cherchez "All Removable Storage classes: Deny all access".
* **Réponse attendue :**
  * État : **A** ou **N'a pas** (si "Deny" est activé, il n'a pas accès).
  * GPO : Notez le nom du GPO effectif.

---

## 4. Synthèse pour le formulaire

| Utilisateur | Ordinateur | Action | État (Menu 1) | GPO Effectif (Menu 2) |
| :--- | :--- | :--- | :--- | :--- |
| **user** | L01 | Caméra | *Peut / Ne peut pas* | *Nom du GPO trouvé* |
| **user2** | D02 | USB | *A / N'a pas* | *Nom du GPO trouvé* |


# DNS


La remarque **"la réponse dépend de la configuration du serveur"** est cruciale. Elle indique qu'il existe deux méthodes de résolution standard pour un serveur DNS Windows lorsqu'il ne connait pas l'adresse (cache vide) :

#### 1. Utilisation des Racines (Root Hints) - *Comportement par défaut*
* **Mécanisme :** Le serveur ne connaît pas la réponse. Il va donc interroger lui-même les serveurs racines (`.`), puis les serveurs TLD (`.com`), puis les serveurs de Microsoft.
* **Type de résolution :** Ce processus où le serveur effectue le travail étape par étape en interrogeant différents serveurs s'appelle une **résolution itérative**.
* **Réponse correspondante :** **C**

#### 2. Utilisation des Redirecteurs (Forwarders)
* **Mécanisme :** Le serveur est configuré pour transmettre tout ce qu'il ne connaît pas à un autre serveur DNS spécifique (ex: `8.8.8.8` ou le DNS du FAI).
* **Type de résolution :** Dans ce cas, il envoie une **requête récursive** au redirecteur (lui demandant : "Trouve la réponse complète pour moi").
* **Réponse correspondante :** **B**

---

### Procédure de vérification (Sur le serveur Windows)

Pour déterminer la bonne réponse dans votre environnement de laboratoire spécifique, suivez cette procédure :

1.  Ouvrez le **Gestionnaire DNS** (commande : `dnsmgmt.msc`).
2.  Faites un clic droit sur le serveur **DC1** → **Propriétés**.
3.  Ouvrez l'onglet **Redirecteurs** (Forwarders).

**Interprétation du résultat :**

* **Cas 1 (Réponse B) :** Si une adresse IP est listée dans cet onglet, le serveur utilise le mode **récursif** vers ce tiers.
* **Cas 2 (Réponse C) :** Si la liste est vide (ou si la case *"Utiliser les racines..."* est cochée et que les redirecteurs échouent), le serveur utilise le mode **itératif** via les racines.

> **Note importante :** Dans la majorité des examens théoriques, si l'énoncé ne précise pas explicitement qu'il y a un redirecteur configuré, on assume le comportement par défaut (Racines). La réponse la plus probable est donc la **C (Itérative)**.

# Trafic 

**Objectif :** Trouver quelle interface a envoyé (sent) le plus de données en utilisant la `ifXTable` sur un port spécifique.

### Procédure et Commandes

Pour répondre à cette question, vous devez procéder en deux étapes : identifier l'index de l'interface qui a le compteur le plus élevé, puis trouver le nom de cette interface.

**1. Trouver la valeur maximale des octets envoyés**
Comme la question mentionne `ifXTable`, nous devons regarder les compteurs "High Capacity" (HC). Pour les octets *envoyés*, l'objet est `ifHCOutOctets`.

Lancez cette commande :

```bash
snmpwalk -v 2c -c examsnmp17 193.190.65.116:1161 ifHCOutOctets

```

*Notez le numéro (l'index) à la fin de la ligne qui a la plus grande valeur (ex: si `ifHCOutOctets.10` est le plus grand, l'index est 10).*

**2. Identifier le nom de cette interface**
Une fois que vous avez l'index (disons X), vous devez trouver à quel nom il correspond (`ifName` fait partie de `ifXTable`).

Lancez cette commande :

```bash
snmpwalk -v 2c -c examsnmp17 193.190.65.116:1161 ifName

```

*Cherchez la ligne correspondant à votre index X (ex: `ifName.10`). Le texte qui suit (ex: `Fa0/1` ou `Gi0/1`) est votre réponse.*

### Réponse à rédiger 

> "J'ai utilisé la commande `snmpwalk` sur l'OID `ifHCOutOctets` pour trouver la valeur la plus élevée, qui correspondait à l'index **[X]**. Ensuite, j'ai vérifié le `ifName` de cet index. L'interface est **[Nom de l'interface, ex: GigabitEthernet0/1]**."



# OID

**Objectif :** Trouver l'OID numérique brut pour `vlanTrunkPortTable`.

### Procédure et Commande

Pour traduire un nom textuel en OID numérique, on utilise la commande `snmptranslate`. L'option `-On` force l'affichage numérique. Il faut préciser le module MIB pour être sûr de trouver le bon objet.

**Commande à utiliser :**

```bash
snmptranslate -On CISCO-VTP-MIB::vlanTrunkPortTable

```

### Réponse attendue

Si la MIB est correctement installée sur votre machine `centos7-examen`, la commande devrait vous retourner :
**`.1.3.6.1.4.1.9.9.46.1.2.1`**


# CDP

### Procédure et Commandes

Pour répondre à cette question, vous devez interroger la MIB spécifique à Cisco Discovery Protocol (`CISCO-CDP-MIB`). Il y a deux informations clés à récupérer : l'identité du voisin et son port.

**1. Trouver les noms des équipements voisins (Device ID)**
Utilisez cette commande pour lister les noms des appareils connectés :

```bash
snmpwalk -v 2c -c examsnmp17 10.12.7.250 CISCO-CDP-MIB::cdpCacheDeviceId

```

* **Interprétation :** Vous obtiendrez une liste de chaînes de caractères (ex: `Switch-Etage1`, `Router-Principal`).

**2. Trouver les ports (Interfaces)**
La question "sur quels ports sont-ils accessibles" peut être interprétée de deux façons. Il est recommandé de donner les deux pour être complet :

* **Le port distant (sur l'appareil voisin) :**
```bash
snmpwalk -v 2c -c examsnmp17 10.12.7.250 CISCO-CDP-MIB::cdpCacheDevicePort

```


* **Le port local (sur le switch 10.12.7.250) :**
L'index retourné par les commandes précédentes correspond à l'interface locale (`ifIndex`). Si vous voulez le nom "humain" du port local (ex: Fa0/1), vous devez regarder l'index dans la table `ifName` :
```bash
snmpwalk -v 2c -c examsnmp17 10.12.7.250 ifName

```



### Modèle de réponse à rédiger

> "En interrogeant la `CISCO-CDP-MIB`, j'ai identifié les équipements suivants :
> 1. **[Nom du Voisin A]** accessible sur le port **[Port A]**.
> 2. **[Nom du Voisin B]** accessible sur le port **[Port B]**.
> 
> 
> Commandes utilisées :
> * `snmpwalk -v 2c -c examsnmp17 10.12.7.250 CISCO-CDP-MIB::cdpCacheDeviceId`
> * `snmpwalk -v 2c -c examsnmp17 10.12.7.250 CISCO-CDP-MIB::cdpCacheDevicePort`"
> 
> 

# Migration VM

Je souhaite déplacer une VM allumée d'un hôte à un autre sans l'éteindre. Quelles sont les contraintes à respecter ? Qu'est-ce qui pourrait faire échouer la migration ?

### Réponse Théorique

Cette opération est connue sous le nom de **vMotion** (migration à chaud).

**Les contraintes (Pré-requis) pour que cela réussisse :**

1. **Stockage Partagé (Shared Storage) :** Les fichiers de la VM (disques vmdk) doivent être stockés sur un emplacement accessible simultanément par les deux hôtes ESXi (ex: SAN, NAS, iSCSI).
2. **Réseau vMotion dédié :** Chaque hôte doit posséder une interface réseau (VMkernel) configurée avec l'option "vMotion" activée. La vitesse recommandée est d'au moins 1 Gbps.
3. **Compatibilité CPU :** Les processeurs des hôtes source et destination doivent être du même constructeur (Intel ou AMD) et avoir des jeux d'instructions compatibles (ou utiliser le mode EVC - *Enhanced vMotion Compatibility*).
4. **Configuration Réseau VM identique :** Le commutateur virtuel de destination doit posséder un "Port Group" (étiquette réseau) portant exactement le même nom que celui utilisé par la VM sur la source (ex: "VM Network").

**Ce qui pourrait faire échouer la migration (Causes fréquentes d'échec) :**

* **Périphérique local connecté :** La VM a un lecteur CD/DVD virtuel connecté à une image ISO locale stockée sur le disque dur de l'hôte source, ou une clé USB locale connectée ("Device mounted").
* **Affinité CPU/Hôte :** Des règles DRS interdisent à la VM de s'exécuter sur l'hôte de destination.
* **Version matérielle VM :** La version du matériel virtuel de la VM est plus récente que ce que l'hôte de destination peut supporter.
* **Incompatibilité CPU :** Tenter de migrer entre un processeur très récent et un très vieux sans EVC activé.

Voici les réponses et explications pour les questions 10 à 14 au format Markdown.

# Jumbo frames

**Question :** En quoi l'utilisation de Jumbo Frames (MTU > 1500) permet-elle parfois d'améliorer les performances réseaux ? Pourquoi son usage n'est-il pas généralisé ?

**Réponse :**

1. **Amélioration des performances :**
* **Réduction de la charge CPU (Overhead) :** En envoyant des paquets plus gros (généralement 9000 octets au lieu de 1500), le système a besoin de traiter moins de paquets pour transférer la même quantité de données. Cela réduit le nombre d'interruptions CPU et le traitement des en-têtes (headers).
* **Efficacité accrue :** Le ratio [Données Utiles / En-têtes] est meilleur. On transporte plus de "vraies" données pour chaque en-tête envoyé.


2. **Pourquoi ce n'est pas généralisé (Contraintes) :**
* **Configuration de bout en bout nécessaire :** Pour que cela fonctionne, **tous** les équipements sur le chemin (cartes réseaux des serveurs, switchs, routeurs, stockage) doivent être configurés avec le même MTU.
* **Risque de "Black Holes" :** Si un seul équipement sur le trajet a un MTU plus petit (ex: 1500) et que le bit "Don't Fragment" est activé, le paquet est simplement jeté. Cela crée des problèmes de connectivité difficiles à diagnostiquer. C'est impossible à gérer sur Internet public, donc réservé aux réseaux locaux dédiés (comme le stockage iSCSI ou vMotion).



# HA

**Question :** La HA permet, en cas de panne d'un hôte, de déplacer les VM sur un autre hôte du cluster...

**Réponse :**

* **o a. Oui, avec une courte interruption de service**

> **Explication :** VMware HA (High Availability) détecte la panne d'un serveur physique. Puisque la mémoire RAM de l'hôte en panne est perdue, les VMs doivent être **redémarrées** sur les hôtes survivants. Il y a donc une interruption de service correspondant au temps de détection de la panne + le temps de boot du système d'exploitation de la VM. (Note : La réponse "sans interruption" correspondrait à la fonctionnalité "Fault Tolerance" ou FT, et non HA).

# Sys RAID

**Question :** Un système RAID permet... (Plusieurs choix possibles)

**Réponses :**

* **[x] 1. de se protéger d'une panne de disque**
* **[x] 3. d'augmenter les performances des I/O disques**

> **Explication :**
> * La protection vient de la redondance (miroir ou parité dans RAID 1, 5, 6, 10).
> * La performance vient du "striping" (écriture parallèle sur plusieurs disques dans RAID 0, 5, 6, 10).
> * *Note : Le RAID ne réduit pas le coût, au contraire, il l'augmente car on "perd" de l'espace disque pour la sécurité.*
> 
> 

---

# RAID

**Question :** Parmi les niveaux de RAID suivant, lequel est généralement préférable pour le stockage des disques virtuels ?

**Réponse :**

* **o d. RAID 10 (mirroring + striping)**

> **Explication :** La virtualisation génère beaucoup d'opérations d'entrées/sorties aléatoires (Random I/O). Le **RAID 10** offre le meilleur compromis : il a l'excellente vitesse de lecture/écriture du RAID 0 et la sécurité du RAID 1. Contrairement au RAID 5 ou 6, il ne souffre pas de pénalité de calcul de parité lors des écritures, ce qui est crucial pour la fluidité des VMs.

# Virtualization et guest

**Question :** La virtualisation permet d'implémenter certaines formes de haute disponibilité sans avoir besoin de la collaboration des systèmes d'exploitation invités.

**Réponse :**

* **o Vrai**

> **Explication :** C'est le principe de la HA au niveau de l'hyperviseur. Si un serveur physique crashe, VMware redémarre la VM ailleurs. Le système d'exploitation invité (Windows ou Linux dans la VM) n'a pas besoin d'être configuré en cluster ou d'être conscient de l'infrastructure sous-jacente ; pour lui, c'est comme s'il avait subi une coupure de courant et redémarrait.
