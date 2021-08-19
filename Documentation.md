# Prise en main du VPS
Lors de la première prise en main du VPS il est préférable de suivre ces étapes : 
* se connecter en root via ssh ( voir section connection VPS )
* Mettre à jour le VPS
```
apt-get update
apt-get upgrade
```
* Lister les utilisateurs
```
cat /etc/passwd 
```
* Créer un nouvel utilisateur
```
adduser ‘nom’
```
* L'ajouter aux Sudoers
```
usermod -aG sudo ‘nom’
```
# Créer une clé SSH et l'importer sur le VPS
* Créer la clé
```
ssh-keygen -t rsa -b 4096
```
* Importer la clé sur le VPS
```
ssh-copy-id -i ~/.ssh/id_rsa.pub < utilisateur >@< ip_du_vps >
```
# Se connecter sur un VPS
* via la commande
```
ssh < utilisateur >@< ip_du_vps > 
```
* tapez ensuite le mot de passe de l'utilisateur ou le mot de passe de votre clé publique

# Démarrer un service sur un VPS

* Installer et configurer Fail2Ban 
* Installer et configurer UFW
* Récupérer les fichiers 
```
git clone https://github.com/LeveauArnaud/Projet-Admin-ll.git
```
* Aller dans le dossier 'arnaud'
```
cd /Projet-Admin-ll/arnaud
```
* Lancer l'installation via la commande 
```
Docker-compose UP
``` 

# Utilisateur Actif & connection par key
* arnaud
* vvandens

# Fail2Ban
## Installation
```
sudo apt-get install fail2ban 
```
## Maintenance 
1. Se déplacer dans le dossier de configuration des prisons de fail2ban
``` 
cd /etc/fail2ban 
``` 
2. Ouvrir et modifier le fichier de configuration jail.conf
```
sudo nano jail.conf
```
3. Redémarrer le service fail2ban pour que les nouvelles configurations soient prises en compte
```
sudo service fail2ban restart
```
4. Vérifiez que fail2ban ait bien pris en compte les nouvelles configurations
```
sudo fail2ban-client status
```

# UFW
## Installation
1. Installer
```
sudo apt install ufw
```
2. Autoriser connection SSH
```
sudo ufw allow SSH
```
3. Activer UFW
```
sudo ufw enable
```
## Maintenance 
1. Autoriser un nouveau port
```
sudo ufw allow < port number >
```
2. Desactiver un port
```
sudo ufw deny < port number >
```
3. Desactiver un port
```
sudo ufw delete < port number >
```
3. Verifier le Status
```
sudo ufw status verbose
```