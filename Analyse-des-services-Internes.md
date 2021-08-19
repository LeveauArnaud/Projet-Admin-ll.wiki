# Besoins techniques
1.  Un serveur SOA INTERNE en zone INTRANET
2.  Un serveur Résolveur en zone INTRANET
3.  Un serveur Web pour l'ERP
4.  Un serveur Base de Données
5.  Gestions des postes Employers

# Identification et comparaison des solutions possibles
## Identification
1. ### DNS
L'entreprise à besoin d'un serveur SOA INTERNE ainsi que d'un résolveur, pour mettre en place ces deux serveurs nous allons utiliser BIND9.

2. ### Web
L'entreprise à besoin d'un serveur WEB pour héberger son ERP, pour mettre en place ce serveur nous allons utiliser Apache.

3. ### Base de Données
L'entreprise à besoin d'un serveur DB, nous allons utiliser le SGBDR "MySQL"

## comparaison
1. ### DNS
Une description et une comparaisons des autres solutions est disponible dans la section [Analyse du DNS PUBLIC](https://github.com/LeveauArnaud/Projet-Admin-ll/wiki/Analyse-du-service-DNS).

2. ### Web
Une description et une comparaisons des autres solutions est disponible dans la section [Analyse du Web Public](https://github.com/LeveauArnaud/Projet-Admin-ll/wiki/Analyse-du-service-Web)

3. ### Base de Données
* MYSQL
rapide, simple d'utilisation, gratuit (bien que certaines licences soit payantes) et qui fait partie des logiciels de gestion de base de données les plus utilisés au monde.

* PostegreSQL
Système de gestion de base de données relationnelle et objet (SGBDRO), disponible selon les termes d'une licence de type BSD. Postgres inclut des fonctionnalités telles que l'héritage de table et la surcharge de fonctions.

* MariaDB
Fork open source communautaire de MySQL, conçu comme un remplacement de MySQL avec plus de fonctionnalités, de nouveaux moteurs de stockage de bonnes performances et open source.
## Eléments de configuration
 - [ ] : Installer et Configurer Apache ( DockerFile )
 - [ ] : Fichier de zone ( SOA INTERNE )
 - [ ] : Resolveur
 - [X] : DB
 - [ ] : WEB ERP
 - [ ] : Gestions des postes Employers
 - [ ] : Tester les services