# Besoins techniques
L'entreprise WoodyToys a besoin de 2 sites web publiques : 
* Un site vitrine Statique qui présente les produits (HTML/CSS)
> disponible via l'adresse : [www.m1-3.ephec-ti.be](//www.m1-3.ephec-ti.be)
* Un site revendeur b2b Dynamique (PHP/MYSQL)
> disponible via l'adresse : [b2b.m1-3.ephec-ti.be](//b2b.m1-3.ephec-ti.be)
* Une Base de donnée pour stocker les différentes données.

# Identification et comparaison des solutions possibles
## Identification
Il existe plusieurs solutions de serveurs webs dont en voici 3 : 
* Apache : 
  * Il est l'un des serveur web les plus utilisés au monde. Il fonctionne principalement sous Unix et Windows. Apache est conçu pour prendre en charge de nombreux modules lui donnant des fonctionnalités supplémentaires
* Nginx : 
  * Logiciel libre et Opensource de web serveur mais peut aussi servir de proxy inverse. Il fait aussi partit du top 3 des serveur web les plus utilisés et contrairement au à la plupart des autres services de ce type, il fonctionne en asynchrone. Logiciel très populaire actuellement.
* IIS : 
  * Il est également l'un des serveur web les plus utilisés au monde sous licence windows.  Mais il possède mauvaises réputation dans ces début en cause de nombreuses failles de sécurité et possède une faible documentation.

## Comparaison
|            | open-source   | IPV6     | Virtual hosting |SSL/TLS |Système supporté|documentation |
| ---------- |:-------------: |:-----:  |:-----:|:-----:|:-----:|:-----:|
|  Apache    |  ✅             |  ✅  |    ✅   |    ✅   |    ✅         | ⭐️⭐️⭐️⭐️⭐️ |
|  Nginx     |  ✅                |   ✅ |    ✅  |    ✅    |    ✅            | ⭐️⭐️⭐️⭐️ |
|  IIS       |  ✅                    |  ✅ |     ✅  |    ✅    |   ❌         | ⭐️⭐️ |

# Choix

Il a été décidé d'utiliser Apache comme serveur Web.<br>
* Serveur web performant, possède une bonne documentation et peut gérer aussi bien des site statique que Dynamique
* L'un des serveurs web les plus utilisés possédant un documentation très large.
* Facile d'utilisation
* Prends en charge de nombreux packages pour répondre aux besoins
* Très bonne stabilité.

# Éléments de configuration
- [X] : Installer et configurer Apache ( DockerFile )
- [X] : Configurer les virtual Host pour les différents sites
- [X] : Mise en place de https
- [X] : Créer les pages web pour le site vitrine et b2b
- [X] : Installer et configurer Mysql ( DockerFile )
- [X] : Créer la DataBase ( DockerFile )
- [X] : Configurer un backend en PHP pour la communication site web/db
- [X] : Tester le service
