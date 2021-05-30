# Identification des risques
### Attaque DDoS" : 
L'objectif est de surcharger le serveur cible de requêtes pour le faire tomber et empêcher aux utilisateurs d'utiliser le service.

### DNS Spoofing & cache poisoning :  
Cette attaque permet de rediriger un utilisateur vers un faux site ou une application malveillante.
Le hacker convainc un serveur DNS d’accepter une adresse IP erronée pour un domaine. Le serveur enregistre l’entrée malveillante dans le cache qui est alors « empoisonné ».

# Contre-mesures contrant les risques identifiés

* Mettre à jour les serveurs DNS
* Cacher la version du serveur
* Mettre en place DNSSEC
* Mettre en place de la redondance
* Empêcher la récursion


# Choix des contre-mesures et justification.
## VPS
* Configuration de Fil2Ban
* Mise à jour du VPS
* Utilisation de private Key et public Key via une connection ssh

## Container Docker
* Mise à jour de Bind9
* Empêcher la récursion pour éviter les attaques DDoS
* Empêcher le transfert de Zone
* DNSSEC ( Pas installé )
Mécanisme de protection côté serveur qui permet de sécuriser la communication du serveur au sein du DNS.