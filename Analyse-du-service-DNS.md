# Besoins techniques
1.  Un serveur SOA EXTERNE en zone DMZ
2.  Un serveur SOA INTERNE en zone INTRANET
3.  Un serveur Resolveur en zone INTRANET

# Identification et comparaison des solutions possibles
### Identification
1.  BIND9 : serveur DNS le plus utilisé sur Internet, spécialement conçu pour les systèmes de type UNIX ( Debian, ubuntu,... )
2.  Dnsmasq : serveur léger conçu pour fournir les services DNS, DHCP, Bootstrap Protocol et TFTP pour un petit réseau,
3.  CoreDNS : serveur DNS écrit en Go (Go est un langage de programmation open source qui facilite la création de logiciels simples , fiables et efficaces). Il peut être utilisé dans une multitude d'environnements en raison de sa flexibilité.
4.  OpenDNS : est un service gratuit de redirection DNS. Il se consulte via deux serveurs DNS récursifs accessibles sous des IP anycast ( technique de routage, qui dirige les données vers le serveur le plus proche )
5.  PowerDNS : serveur DNS permettant de gérer des noms de domaines dans une base de données PostgreSQL ou MySQL

### comparaison
| Solution    | Documentation | SOA                 | Résolveur DNS      | 
| ----------- |:-------------:| :------------------:|-------------------:|
| BIND9       |   ⭐️⭐️⭐️⭐️⭐️    |         ✅          |         ✅         |
| Dnsmasq     |   ⭐️⭐️⭐️       |         🅾️          |         ✅         |
| CoreDNS     |   ⭐️⭐️⭐️       |         🅾️          |         ✅         |
| OpenDNS     |   ⭐️⭐️⭐️       |         🅾️          |         ✅         |
| PowerDNS    |   ⭐️⭐️⭐️       |         🅾️          |         🅾️         |

# Choix, descriptif précis et justification de la solution

Le choix à été d'utiliser BIND9 comme serveur DNS car même si c'est le plus ancien il est le plus utilisé au monde, spécialement sur les systèmes de type UNIX et il possède une documentation et communauté importante, ce qui est utile pour une recherche d'informations rapide.

En plus d'est très flexible et stable, il peut être utilisé à la fois comme serveur faisant autorité et comme résolveur DNS.

Malgré ces points positif, il possède un point négatif : obligation de le redémarrer après une modification.

# Eléments de configuration
 - [X] : DockerFile
 - [X] : Fichier de zone ( SOA EXTERNE )
 - [ ] : Fichier de zone ( SOA INTERNE )
 - [ ] : Resolveur
