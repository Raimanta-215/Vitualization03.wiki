1: Ajouter un hote à un cluster, Schéma


2:C'est quoi le PDC et comment changer de DC, qu'est ce qu'il fait s'il est KO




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


6: Qu'est ce que c'est la SAN

