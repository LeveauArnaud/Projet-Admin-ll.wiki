# Modélisation du réseau

![https://github.com/LeveauArnaud/Projet-Admin-ll/blob/main/images%20wiki/Projet%20Admin%20II%20-%20logique.png](https://github.com/LeveauArnaud/Projet-Admin-ll/blob/main/images%20wiki/Projet%20Admin%20II%20-%20logique.png)
# Schéma du prototype
Étant seul dans mon groupe pour la réalisation du projet seulement une partie du prototype à été réalisé.
C'est à dire les services suivants : 
* DNS PUBLIC
* WEB PUBLIC
Le détail de l'implémentation de ces services se trouve sur le schéma ci dessous.
![https://github.com/LeveauArnaud/Projet-Admin-ll/blob/main/images%20wiki/Projet%20Admin%20II%20-%20physique.png](https://github.com/LeveauArnaud/Projet-Admin-ll/blob/main/images%20wiki/Projet%20Admin%20II%20-%20physique.png)

# Plan D'adressage

| Physique                            | Zone                | IP                                   |
|-------------------------------------|---------------------|--------------------------------------|
| - Direction<br>- Secrétariat        | Direction           | 192.168.0.0 /24                      |
| - Comptabilité<br>- Commerciaux     | Administratif       | 192.168.1.0 /24                      |
| - Hangar<br>- Atelier de production | Atelier             | 192.168.2.0 /24                      |
| - Serveurs                          | - DMZ<br>- INTRANET | - 172.16.1.0 /24<br>- 172.16.0.0 /24 |