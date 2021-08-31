# Utilisateur
Pour apporter de la sécurité dans la base de donné, on peut y ajouter différents utilisateurs avec des droits appropriés ainsi que l'utilisation de mots de passe forts.
En effet il est préférable de ne pas utiliser l'utilisateur root pour accéder à la DB, car celui-ci possède un accès total à toute les DB et tables du serveur Mysql.
 
1) Modifier le mot de passe du root.
2) Créer un compte pour l'administrateur de la DB avec les permissions adéquates.
> Voici une configuration possible pour l'administrateur : 
On crée les utilisateurs.
```
CREATE USER 'woody_admin'@'localhost' IDENTIFIED BY 'admin';
CREATE USER 'woody_admin'@'172.16.0.1' IDENTIFIED BY 'admin';
CREATE USER 'woody_admin'@'135.125.101.189' IDENTIFIED BY 'admin';
```
On ajoute les permissions
```
GRANT ALL PRIVILEGES ON woodytoys_db.* TO 'woody_admin'@'localhost';
GRANT ALL PRIVILEGES ON woodytoys_db.* TO 'woody_admin'@'172.16.0.1';
GRANT ALL PRIVILEGES ON woodytoys_db.* TO 'woody_admin'@'135.125.101.189';
```

3) Créer un/ou plusieurs compte(s) en fonction des besoins avec les permissions adéquates.
> Voici une configuration possible pour un compte utilisateur marketing: 
> Celui pourra lire, ajouter ou modifier des données de la table client.
On crée les utilisateurs.
```
CREATE USER 'woody_marketing'@'localhost' IDENTIFIED BY 'Passw0rd!';
CREATE USER 'woody_marketing'@'172.16.0.1' IDENTIFIED BY 'Passw0rd!';
CREATE USER 'woody_marketing'@'135.125.101.189' IDENTIFIED BY 'Passw0rd!';
```
On ajoute les permissions
```
GRANT INSERT,SELECT,UPDATE ON woodytoys_db.client TO 'woody_marketing'@'localhost';
GRANT INSERT,SELECT,UPDATE ON woodytoys_db.client TO 'woody_marketing'@'172.16.0.1';
GRANT INSERT,SELECT,UPDATE ON woodytoys_db.client TO 'woody_marketing'@'135.125.101.189';
```

## Voici une liste des différents droits possibles : 
* _**ALL PRIVILEGES**_ : comme nous l'avons vu précédemment, cela donne à l'utilisateur de MySQL un total accès à une base de données désignée (ou un accès global à l'ensemble du système si aucune base de données n'est sélectionnée)
* _**CREATE**_ : permet de créer de nouvelles tables ou bases de données
* _**DROP**_   : permet de supprimer des tables ou des bases de données
* _**DELETE**_ : permet de supprimer des lignes des tables
* _**INSERT**_ : permet d'insérer des lignes dans les tables
* _**SELECT**_ : permet d'utiliser la commande SELECT pour lire des bases de données
* _**UPDATE**_ : permet de mettre à jour les lignes d'une table

## Guide utilisateur
Voici une liste de commandes, permettant de gérer les utilisateurs.
### Créer un utilisateur
`CREATE USER < nom_utilisateur >@< ip address > IDENTIFIED BY < mot de passe >;`
### Ajouter des permissions à un utilisateur
`GRANT < permission > ON < base de données >.< table > TO < nom utilisateur >@< ip address >;`
### Supprimer des permissions à un utilisateur
`REVOKE < permission > ON < base de données >.< table > FROM < nom utilisateur >@< ip address >;`
### Afficher les permissions d'un utilisateur
`SHOW GRANTS FOR < nom utilisateur >@< ip address >;`

# SQL INJECTION
Une personne mal intentionnée peut utiliser les données saisies par l’utilisateur via un formulaire en utilisant des caractères utilisés en sql( les guillemets, point-virgule,...), ce qui lui permettrait d'altérer la database.

Pour se protéger d'une attaque SQL INJECTION, plusieurs solutions sont possibles : 
* Vérifier la saisie automatique des formulaires
  * en vérifiant si le type de données envoyés et bien le type de données attendu.
  * en remplaçant les caractères problématique par '\' via l'utilisation de `mysqli_real_escape_string()` en php

* Ne pas envoyer de message d'erreur qui indique la structure de notre database
* Supprimer les comptes utilisateurs inutiles
* Mettre à jour régulièrement le serveur MY_SQL
* Enregistrer dans la DB les données sensibles ( tel que les credentials ) de manière chiffrée