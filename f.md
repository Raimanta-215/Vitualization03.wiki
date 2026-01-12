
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