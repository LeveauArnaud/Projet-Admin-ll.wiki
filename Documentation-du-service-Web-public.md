# Organisation des configurations
## WEB-DMZ

Les fichiers de configurations se trouve dans le dossier web-dmz, On y trouve les fichiers suivants :
* DockerFile, il contient la configuration notre image Docker
* Apache.conf,  il contient la configuration principale d'apache
* b2b.conf et b2b-le-ssl.conf, contiennent la configuration de notre hôte virtuel b2b
* www.conf et www-le-ssl.conf, contiennent la configuration de notre hôte virtuel www
* Le dossier www contient les 2 sites webs publiques.

# Détails des différents fichiers
## Dockerfile web-dmz

```
#Initialisation à partir de l'image romeoz/docker-apache-php
#https://hub.docker.com/r/romeoz/docker-apache-php
FROM romeoz/docker-apache-php

# Install des packages utiles
RUN apt-get update -y
RUN apt-get install -y net-tools
RUN apt-get install -y iputils-ping
RUN apt-get install -y nano vim
RUN apt-get install -y dnsutils
RUN apt-get install -y elinks curl

# Ajoute les datas des sites web / VirtualHosts
ADD ./www/ /var/www/
ADD ./sites-available/ /etc/apache2/sites-available/

# Utilisation de certbot pour le https
RUN apt-get install -y software-properties-common 
RUN apt-get install -y python-certbot-apache

# Ajoute les configuration d'apache
COPY apache2.conf /etc/apache2/apache2.conf

# Active les VirtualHosts 
RUN a2ensite b2b.conf
RUN a2ensite www.conf

# Restart le service pour activer les VirtualHosts
RUN service apache2 restart
```
## Apache.conf
[lien vers le fichier](https://github.com/LeveauArnaud/Projet-Admin-ll/blob/main/arnaud/Web-dmz/apache2.conf)
## b2b
[lien vers le fichier : b2b.conf](https://github.com/LeveauArnaud/Projet-Admin-ll/blob/main/arnaud/Web-dmz/sites-available/b2b.conf)
[lien vers le fichier : b2b-le-ssl.conf](https://github.com/LeveauArnaud/Projet-Admin-ll/blob/main/arnaud/Web-dmz/sites-available/b2b-le-ssl.conf)
## www
[lien vers le fichier : www.conf](https://github.com/LeveauArnaud/Projet-Admin-ll/blob/main/arnaud/Web-dmz/sites-available/www.conf)
[lien vers le fichier : www-le-ssl.conf](https://github.com/LeveauArnaud/Projet-Admin-ll/blob/main/arnaud/Web-dmz/sites-available/www-le-ssl.conf)

# Maintenance
## Mise à jour d'apache<br>
`apt-get update`<br>
`apt-get upgrade`

## Ajouter une page web
Pour ajouter une nouvelle page web il faut  : 
1. se rendre dans le container via la commande <br>
`docker exec -it < id du container > bash`
2. Ajouter la nouvelle page dans le dossier du site web correspondent ( /var/www/b2b ou /var/www  ) <br>
` nano < nouvelle page >`
3. Sauvegarder la nouvelle page

## Modifier une page web
Pour modifier une page web il faut  : 
1. se rentre dans le container via la commande <br>
`docker exec -it < id du container > bash`
2. Accéder au dossier racine du site ( /var/www/<site>  )
3. Modifier la page : <br>
`nano < page >`
4. Sauvegarder la page modifiée 

## Ajouter un site web
Pour ajouter un nouveau site web il faut  : 

1. se rendre dans le container via la commande <br> `docker exec -it <id du container> bash`

2. se rendre le dossier sites-available via <br> `cd /etc/apache2/sites-available/` 
3. créer et configurer les fichiers de notre hôte virtuel : 
  * < nouveau site web >.conf
  * < nouveau site web >-le-ssl.conf
4. Activer les configurations : <br>
` a2ensite <nouveau site>.conf `<br>
` service apache2 reload `
5. Ajouter le RR dans le DNS :

## Supprimer un site web
Pour supprimer un site web il faut  : 

1. se rendre dans le container via la commande <br> `docker exec -it <id du container> bash`

2. se rendre le dossier sites-available via <br> `cd /etc/apache2/sites-available/`
3. Supprimer les configurations : <br>
` a2dissite <site>.conf ` 
4. supprimer les fichiers de notre hôte virtuel : 
  * < site web >.conf
  * < site web >-le-ssl.conf
5. Recharger les configurations : <br>
` service apache2 reload `
6. Supprimer le RR dans le DNS : 

## Modifier les configuration d'un site web
Pour modifier un site web il faut  : 

1. se rendre dans le container via la commande <br> `docker exec -it <id du container> bash`

2. se rendre le dossier sites-available via <br> `cd /etc/apache2/sites-available/` 
3. modifier les fichiers de notre hôte virtuel : 
  * < site web >.conf
  * < site web >-le-ssl.conf
4. Activer les configurations : <br>
` a2ensite <nouveau site>.conf `<br>
` service apache2 reload `
5. Ajouter le RR dans le DNS : 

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
En cas de dysfonctionnement d'un des site web, on peut : 
* consulter les logs dans le dossier suivant '/var/log/apache2' de notre container. On y trouve les fichiers suivants:
  * access.log: Il se compose d'une multitude de lignes où chaque ligne correspondant à une requête.
  * error.log: Journal des erreurs du serveur lors du traitement des requêtes.
* Vérifier la syntax des fichiers
  * `apachectl -t`
  * `apache2ctl -t`
* Vérifier la config des VirtualHosts dans le dossier `/etc/apache2/sites-available/`

# Erreurs fréquentes
* Un fichier de configuration mal configuré
* Erreur PHP, par exemple : 
  * la page PHP n'affiche aucun contenu, il faut alors vérifier les logs
* Ne pas oublier d'ouvrir les ports adéquats sur le Fire-wall
   *Vérifier si les ports sont ouverts 
```
 ufw status verbose
```
   *Ouvrir le port si il est fermé
```
  ufw allow < port >
```