# Risques et Vulnérabilités
* Attaque DDoS
* Transfert de données non sécurisés (HTTP )

# Risques et Vulnérabilités
* Mise en place D'HTTPS
* Mise à jour régulière du serveur
* Mise en place de redondance

# Contre-mesures mise en place et justifications
## VPS
* Mise à jour du vps
* Utilisation de Fail2Ban
* Utilisation de private Key et public Key via une connection ssh
## Container Docker
* ### Sécurité au niveau du serveur
Les lignes suivantes ont été modifiées dans le fichier apache2.conf (`/etc/apache2/apache2.conf)`
```
ServerSignature Off
ServerTokens Prod
```
Ceci fait en sorte que notre serveur ne partage une signature avec les informations sur sa version d'apache aux utilisateur n'ayant pas accès.

* ### HTTPS
Utilisation de certbot pour fournir un certificat ssl au site web.