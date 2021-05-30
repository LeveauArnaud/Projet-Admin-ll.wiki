# Sécurité au niveau du serveur
Les lignes suivantes ont été modifiées dans le fichier apache2.conf (`/etc/apache2/apache2.conf)`
```
ServerSignature Off
ServerTokens Prod
```
Ceci fait en sorte que notre serveur ne partage une signature avec les informations sur sa version d'apache aux utilisateur n'ayant pas accès.
# HTTPS
Utilisation de certbot pour fournir un certificat ssl au site web.