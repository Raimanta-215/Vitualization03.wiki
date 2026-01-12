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
