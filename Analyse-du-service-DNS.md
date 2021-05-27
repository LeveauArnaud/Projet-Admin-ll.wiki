# Besoins techniques
1.  Un serveur SOA EXTERNE 
2.  Un serveur SOA INTERNE
3.  Un serveur Resolveur

# Identification et comparaison des solutions possibles
### Identification
1.  BIND9 : serveur DNS le plus utilisé sur Internet, spécialement conçu pour les systèmes de type UNIX ( Debian, ubuntu,... )
2.  Dnsmasq : serveur léger conçu pour fournir les services DNS, DHCP, Bootstrap Protocol et TFTP pour un petit réseau,
3.  CoreDNS : serveur DNS écrit en Go (Go est un langage de programmation open source qui facilite la création de logiciels simples , fiables et efficaces). Il peut être utilisé dans une multitude d'environnements en raison de sa flexibilité.
4.  OpenDNS : est un service gratuit de redirection DNS. Il se consulte via deux serveurs DNS récursifs accessibles sous des IP anycast ( technique de routage, qui dirige les données vers le serveur le plus proche )
5.  PowerDNS : serveur DNS permetant de gérer des noms de domaines dans une base de données PostgreSQL ou MySQL

### comparaison
| Solution    | Documentation | Serveur autoritaire | Résolveur récursif | 
| ----------- |:-------------:| :------------------:|-------------------:|
| BIND9       |   ⭐️⭐️⭐️⭐️⭐️    |         ✅          |         ✅         |
| Dnsmasq     |   ⭐️⭐️⭐️       |         ✅          |         ✅         |
| CoreDNS     |   ⭐️⭐️⭐️       |         🅾️          |         ✅         |
| OpenDNS     |   ⭐️⭐️⭐️       |         🅾️          |         ✅         |
| PowerDNS    |   ⭐️⭐️⭐️       |         🅾️          |         🅾️         |