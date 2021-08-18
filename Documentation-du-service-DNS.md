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

	// Configure the IPs to listen on here.
	listen-on { any; };
	listen-on-v6 { none; };

	// If you want to allow only specific hosts to use the DNS server:
	allow-query { any; };

	// Specify a list of IPs/masks to allow zone transfers to here.
	//
	// You can override this on a per-zone basis by specifying this inside a zone
	// block.
	//
	// Warning: Removing this block will cause BIND to revert to its default
	//          behaviour of allowing zone transfers to any host (!).
	allow-transfer {
		none;
	};

	// If you have problems and are behind a firewall:
	//query-source address * port 53;

	pid-file "/var/run/named/named.pid";

	// Changing this is NOT RECOMMENDED; see the notes above and in
	// named.conf.recursive.
	allow-recursion { none; };
	recursion no;
};
//Définition de la zone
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
                        259200      ; Refresh
                        86400       ; Retry
                        2419200     ; Expire
                        604800 )    ; Negative Cache TTL
;
; configs du NS
@           IN      NS      ns.m1-3.ephec-ti.be.
ns          IN      A       135.125.101.189

; nom de domaine pour le Web publique
b2b         IN      A       135.125.101.189
www         IN      A       135.125.101.189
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
[mxtoolbox.com](//:www.mxtoolbox.com) permet de tester les MX Records d'un domaine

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