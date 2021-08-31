# Organisation des configurations
## SOA externe
Les fichiers de configuration se trouvent dans le dossier SOA-ext.
On y trouve les fichiers suivants : 
- Dockerfile, il contient la configuration de l'image Docker
- named.conf, il contient la configuration du serveur DNS
- m1-3.ephec-ti.be, il contient la configuration de la zone
# Détails des différents fichiers
## Dockerfile SOA-ext
``` 
#Initialisation à partir de l'image resystit/bind9
FROM resystit/bind9

# Ajout de packages
RUN apk update && apk add curl vim wget nano bash openrc --no-cache

#Copie des fichiers de configuration
COPY named.conf /etc/bind/named.conf
COPY m1-3.ephec-ti.be /etc/bind/m1-3.ephec-ti.be

#Commande effectuée au démarrage du conteneur
CMD ["named", "-c", "/etc/bind/named.conf", "-g", "-u", "named"]
```
## named.conf
```
options {
        directory "/var/bind";

        // Ne pas rendre publique la version de BIND
        version none;

        // Définit utilisation IPV4.
        listen-on { any; };
        listen-on-v6 { none; };

        // Ne pas transférer les informations de zones aux DNS secondaires dans notre un cas 1 seul DNS
        allow-transfer {
                none;
        };

        // Spécifie le fichier dans lequel le démon nommé écrit sa valeur PID 
        pid-file "/var/run/named/named.pid";

        // Emceche la récusrion, permet d'eviter les attaques DDOS
        allow-recursion { none; };
        recursion no;

        // empêche que d'éventuels données supplémentaires soient envoyés pour éviter le cache-poisoning
        additional-from-cache no;
        additional-from-auth no;
};


// Definition de la zone a utiliser
// nom de la zone
// type de zone
// chemin de la zone
zone "m1-3.ephec-ti.be" {
    type master;
    file "/etc/bind/m1-3.ephec-ti.be";
};
```
## m1-3.ephec-ti.be
Le fichier de zone m1-3.ephec-ti.be traduit tous les services du réseaux en zone DMZ en nom de domaine accessible depuis l'extérieur.
```
$ORIGIN m1-3.ephec-ti.be.
$TTL 604800
@       IN      SOA     ns.m1-3.ephec-ti.be. a.leveau.students.ephec.be. (
                        1           ; Serial
                        604800      ; Refresh
                        86400       ; Retry
                        2419200     ; Expire
                        604800 )    ; Negative Cache TTL
;
; name servers - NS record
@           IN      NS      ns.m1-3.ephec-ti.be.
@			IN      MX  10  mail

; name servers - A record
ns          IN      A       135.125.101.189

; Services Web
serverWeb	IN	    A		135.125.101.189
b2b         IN      CNAME   serverWeb
www         IN      CNAME   serverWeb

; Services Mail
mail        IN      A       135.125.101.189
smtp        IN      CNAME   mail
pop3        IN      CNAME   mail
imap        IN      CNAME   mail

; Services VoIP
_sip._udp	SRV     0       0       5060        sip 
_sip._tcp 	SRV     0       0       5060        sip
sip 		IN	    A	    135.125.101.189
```
# Maintenance
## Modification du SOA_EXT
* rentrer dans le container
``` 
docker exec -it soa-ext bash
```
* Une fois dans le container, les fichiers de configurations du serveur DNS se trouvent dans le dossier `/etc/bind`
``` 
cd /etc/bind
```
* Pour Modifier/Ajouter/Supprimer une Zone, il suffit d'ouvrir le fichier named.conf
``` 
nano named.conf
```
* Pour Modifier/Ajouter/Supprimer un RR d'une zone, il suffit d'ouvrir le fichier de cette zone
``` 
nano <nom de la zone>
```
_exemple pour modifier les RR de la zone m1-3.ephec-ti.be_
![](https://github.com/LeveauArnaud/Projet-Admin-ll/blob/main/images%20wiki/Screenshot%202021-08-18%20at%2010.42.20.png)

* Procédure lors de Modification/Ajoute/Suppression d'un RR dans une zone

Le service est rajouté dans le fichier de zone de la manière suivante :
```
< nom du service > IN < RR > < adresse IP > 
```
Une fois le fichier de zone modifié, il faut recharger le fichier de zone dans le serveur DNS via la commande : 
```
service named reload
```
Voici une liste des RR fréquemments utilisés : 
Quelques Ressources Records (RR) utiles:

* A => définit une adresse IPv4
* AAAA => définit une adresse IPv6
* SOA => Définit le serveur d'autorité du domaine
* CNAME => Permet de réaliser un alias (un raccourci) d'un hôte vers un autre.
* MX => Définit le serveur mail du domaine
* SRV => Permet de localiser un service
* NS => Permet déléguer la gestion d'une zone à un serveur de nom faisant autorité


# Troubleshooting
## LOG 

Il est possible de vérifier les logs du serveur depuis : 
* l'extérieur du conteneur, via la commande 
``` 
docker log <nom du conteneur> 
```
* l'intérieur du conteneur, dans le dossier bind
``` 
/var/log/bind/
```
## DIG

Il est possible de vérifier l'état du DNS en interrogeant directement le serveur.
Nous allons donc utiliser la commande `dig` 
_voici quelques commandes de `dig`_
*Vérifier le `NS` d'un domaine
```
dig -t NS < Nom du Domaine >
``` 
*Vérifier le `SOA` d'un domaine
```
dig -t SOA < Nom du Domaine >
``` 
*Vérifier le `MX` d'un domaine
```
dig -t MX < Nom du Domaine >
``` 

## MXtoolbox
[mxtoolbox.com](//www.mxtoolbox.com) permet de tester les MX Records d'un domaine

# Erreurs fréquentes
* Ouvrir le port 53 en UDP/TCP pour le container du service
> Solution
* Dans le docker-compose 
```
ports:
      - "53:53/tcp"
      - "53:53/udp"
```
* Dans le dockerfile
``` 
expose 53/udp
expose 53/tcp
```
* Déléguer la gestion d'une zone à un serveur de nom faisant autorité
> Solution
* Rajouter le RR suivant : 
``` 
< nom_du_domaine > IN NS < ns.nom_du_domaine >
``` 