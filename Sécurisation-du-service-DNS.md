# Identification des risques
### DoS/DDoS ( Attaque par dénis de services ) : 
L'objectif est de surcharger le serveur cible de requêtes pour le faire tomber et empêcher aux utilisateurs d'utiliser le service.

### DNS Spoofing & cache poisoning :  
Cette attaque permet de rediriger un utilisateur vers un faux site ou une application malveillante.
Le hacker convainc un serveur DNS d’accepter une adresse IP erronée pour un domaine. Le serveur enregistre l’entrée malveillante dans le cache qui est alors « empoisonné ».

# Contre-mesures contre les risques identifiés

* Mettre à jour les serveurs DNS

* Cacher la version du serveur DNS ( dans notre cas Bind )
  * Ceci permet de freiner la recherche de faille dans le serveur

* Mettre en place DNSSEC
  * Permet de sécuriser l'authenticité de la réponse du serveur DNS via l'utilisation de paire de clés publique-privée. 
  * Lorsque le navigateur envoie une requête, celle-ci revient avec une clé d'authentification qui atteste que l'IP renvoyée est la bonne
* Mettre en place de la redondance afin de que si le service venait à tomber, il pourrait être remplacé.
* Réduction du TTL
* Limiter le cache pour qu'il ne garde pas d'enregistrements additionnels
* Désactiver le transfert de zone si on ne dispose que d'un serveur DNS pour éviter l'envoi des fichiers de zones à un autre serveur

# Choix des contre-mesures et justification.
## VPS

* Configuration de Fil2Ban
* Mise à jour du VPS
* Utilisation de private Key et public Key via une connection ssh

## Container Docker
* Mise à jour de Bind9
* Empêcher la récursion pour éviter les attaques DDoS
  * Dans le fichier `named.conf`, ajouter la ligne : 
   ```
   recursion no;
   ```
* Eviter de passer des informations supplémentaires dans les réponses dns
  * Dans le fichier `named.conf`, ajouter la ligne : 
   ```
   additional-from-cache no;
   additional-from-auth no;
   ```
* Empêcher le transfert de Zone
  * Dans le fichier `named.conf`, ajouter la ligne : 
   ```
   allow-transfer { none; }
   ```
* Cacher la version du serveur DNS
  * Dans le fichier `named.conf`, ajouter la ligne : 
   ```
   version "Unknown";
   ``` 
* DNSSEC ( Pas installé )