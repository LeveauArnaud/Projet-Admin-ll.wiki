# Modélisation du réseau
Le réseau de l'entreprise WoodyToys est divisé en 5 Zones protégées par un Pare-feu, dans chacunes des zones on retrouve des éléments physiques/Lieux de l'entreprise ( [Plan D'adressage](https://github.com/LeveauArnaud/Projet-Admin-ll/wiki/Analyse-service-analuse-schema#plan-dadressage)).

Voici la liste des différentes zones :  
* DMZ
  * Contient tous les services accessibles via l'extérieur ( SOA_ext, WEB_ext, MAIL, VOIP )
* INTRANET
  * Contient tous les services accessibles via l'intérieur ( SOA_int, WEB_intt, DB, RESOLVEUR )
* ATELIER
  * Comprend l'hangar et l'atelier de production
* ADMINISTRATIF
  * Comprend la comptabilité et les commerciaux
* DIRECTION
  * Comprend la direction et le secrétariat

Le détail du réseau de l'entreprise se trouve sur le schéma ci dessous.

![https://github.com/LeveauArnaud/Projet-Admin-ll/blob/main/images%20wiki/Projet%20Admin%20II%20-%20logique.png](https://github.com/LeveauArnaud/Projet-Admin-ll/blob/main/images%20wiki/Projet%20Admin%20II%20-%20logique.png)
# Schéma du prototype
Étant seul dans mon groupe pour la réalisation du projet seulement une partie du prototype à été réalisé.
C'est à dire les services suivants : 
* DNS PUBLIC
* WEB PUBLIC

Le détail de l'implémentation de ces services se trouve sur le schéma ci dessous.
![https://github.com/LeveauArnaud/Projet-Admin-ll/blob/main/images%20wiki/Projet%20Admin%20II%20-%20physique3.png](https://github.com/LeveauArnaud/Projet-Admin-ll/blob/main/images%20wiki/Projet%20Admin%20II%20-%20physique3.png)

# Plan D'adressage

| Physique                            | Zone                | IP                                   |
|-------------------------------------|---------------------|--------------------------------------|
| - Direction<br>- Secrétariat        | Direction           | 192.168.0.0 /24                      |
| - Comptabilité<br>- Commerciaux     | Administratif       | 192.168.1.0 /24                      |
| - Hangar<br>- Atelier de production | Atelier             | 192.168.2.0 /24                      |
| - Serveurs                          | - DMZ<br>- INTRANET | - 172.16.1.0 /24<br>- 172.16.0.0 /24 |