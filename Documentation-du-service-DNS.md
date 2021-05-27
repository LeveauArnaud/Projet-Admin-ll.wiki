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
# Troubleshooting
Il est possible de vérifier les logs du serveur depuis : 
* l'extérieur du conteneur, via la commande 
``` 
docker log <nom du conteneur> 
```
* l'intérieur du conteneur, dans le dossier bind
``` 
/var/log/bind/
```