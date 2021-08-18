# Risques et Vulnérabilités
* Attaques DOS ou DDOS
  * Attaque qui consiste à envoyer de multiples requêtes à une ressource Web dans le but de bloquer son fonctionnement

* SQL Injections 
  * Elle permet d'injecter dans la requête SQL en cours un morceau de requête non prévu par le système et pouvant en compromettre la sécurité du service web

* Communication non sécurisé entre le client et le service web, une tierce personne pourrait usurper l'identité du client

* Cross Site Request Forgery 
  * Force le navigateur de l'utilisateur à envoyer des requêtes modifiées au site cible ce qui permet de changer des éléments du site avec les permissions de l'utilisateur

# Contre-mesures possibles

* Mise en place D'HTTPS pour les sites web
* Mise à jour régulière du serveur Apache
* Mise en place de redondance
* Crypter les données importantes ( crédentials,.. ) 
* Utiliser un certificat SSL/TLS pour l'établissement d'une liaison cryptée
* Utiliser un système de double authentification

# Contre-mesures mises en place et justifications
## VPS
* Mise à jour du vps
* Utilisation de Fail2Ban
* Utilisation de private Key et public Key via une connection ssh
* Utilisation d'un fireWall ( voir sécu prototype )
* Utilisation de fail2ban ( voir sécu prototype )

## Container Docker
* ### Sécurité au niveau du serveur
Les lignes suivantes ont été modifiées dans le fichier apache2.conf (`/etc/apache2/apache2.conf)`
```
ServerSignature Off
ServerTokens Prod
```
Ceci fait en sorte que notre serveur ne partage une signature avec les informations sur sa version d'apache aux utilisateur n'ayant pas accès.

* ### HTTPS
Utilisation de certbot pour fournir un certificat ssl aux sites web.
Ces certificats ssl permettent que l’écoute des échanges serveur-client soit impossible afin que les données interceptées ne puissent pas être utilisées par des tiers ( voir sécu prototype )
