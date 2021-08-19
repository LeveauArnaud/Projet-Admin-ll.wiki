# Fail2Ban
Logiciel libre de sécurité développé en langage Python. Fail2ban communique dans les fichiers de logs les adresses IP potentiellement suspectes. Par exemple, au cas où ces adresses essayent à plusieurs reprises de s’identifier avec de mauvais identifiants. Un certain nombre de tentatives échouées entraîne ensuite automatiquement le blocage de l’adresse IP pendant une période préalablement programmée ( voir plus bas ).

```
* maxretry ( nombre d'échec avant qu'une ip ne soit bannie ) = 5
* bantime ( période en secondes pendant lequel une ip est bannie ) = 10m
```
# UFW
UFW ou Uncomplicated FireWall est logiciel pour configurer un par-feu en ligne de commande et ainsi éviter des failles de sécurités.
Aprés l'installation, tous les ports ont été désactivé pour ouvrir uniquement ceux nécessaire pour le projet.

```
debian@vps-d4bdfb11:/$ sudo ufw status
Status: active

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW       Anywhere                  
22                         ALLOW       Anywhere                  
80                         ALLOW       Anywhere                  
443                        ALLOW       Anywhere                  
53                         ALLOW       Anywhere
5000                       ALLOW       Anywhere        
```
# Autres 
### Sécurisation propre à chaque service, définie dans la section sécurisation du service