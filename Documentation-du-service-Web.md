# Organisation des configurations
Les fichiers de configurations du service web se trouve dans le dossier web-dmz, On y trouve les fichiers suivants :
* DockerFile, il contient la configuration notre image Docker
* Apache.conf,  il contient la configuration principale d'apache
* b2b.conf, il contient la configuration de notre hôte virtuel b2b
* www.conf, il contient la configuration de notre hôte virtuel www

# Détails des différents fichiers
## Dockerfile web-dmz

```
#https://hub.docker.com/r/romeoz/docker-apache-php
FROM romeoz/docker-apache-php

# Install some useful tools for debugging
RUN apt-get update -y
RUN apt-get install -y net-tools
RUN apt-get install -y iputils-ping
RUN apt-get install -y nano vim
RUN apt-get install -y dnsutils
RUN apt-get install -y elinks curl

# Add the reuired files so that the apache server can initialize all virtualhosts.
ADD ./www/ /var/www/
ADD ./sites-available/ /etc/apache2/sites-available/

# Encryption port 443 configuration files
RUN apt-get install -y software-properties-common
RUN apt-get install -y python-certbot-apache

# Security bonus for apache 403 or 404 error
COPY apache2.conf /etc/apache2/apache2.conf

# Enable the virtulhosts. 
# ADD VirtualHosts HERE ! 
RUN a2ensite b2b.conf
RUN a2ensite www.conf

# Restart the apache service to 'activate' the virtual hosts
RUN service apache2 restart
```
# Maintenance
## Mise à jour d'apache
`apt-get update`
`apt-get upgrade`
## Ajout page web
Pour ajouter une nouvelle page web il faut  : 
1. se rentre dans le container via la commande 
- `docker exec -it <id du container> bash`
2. Ajouter la nouvelle page dans le dossier du site web correspondent ( /var/b2b ou /var/www  )
## Certificat ssl 
Pour renouveler le certificat il faut  : 
1. se rentre dans le container via la commande 
- `docker exec -it <id du container> bash`
2. Dans le dossier /usr/bin/ lancer certbot
- `./certbot`
3. Accepter tout ce qu'ils disent, si les configurations DNS sont correctes, nos sites web sont détectés et les fichiers de configurations vont être modifiés. Nos sites web sont maintenant sécurisés.
4. Nous pouvons vérifier les configuration sur le site www.ssllabs.com : 
* [b2b](https://www.ssllabs.com/ssltest/analyze.html?d=b2b.m1-3.ephec-ti.be)
* [www](https://www.ssllabs.com/ssltest/analyze.html?d=www.m1-3.ephec-ti.be)

# Troubleshooting
En cas de dysfonctionnement d'un des site web, on peut consulter les logs dans le dossier suivant '/var/log/apache2' de notre container. On y trouve les fichiers suivants:
* access.log: Il se compose d'une multitude de lignes où chaque ligne correspondant à une requête.
* error.log: Journal des erreurs du serveur lors du traitement des requêtes.