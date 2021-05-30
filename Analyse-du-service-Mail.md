# Besoins techniques
* Serveur SMTP ( envoie de mail )
* Serveur IMAP/POP3 ( Visualiser les Email )
* Attribution d'adresses mails aux employés ( format : nom.prenom@woodytoys.be)
* Attribution d'adresses mails génériques ( contact@woodytoys.be et b2b@woodytoys.be )
* Indiquer le MX du serveur mail dans le SOA Externe

# Identification et comparaison des solutions possibles
* Postfix ( SMTP )
Serveur de messagerie électronique et un logiciel libre développé par Wietse Venema et plusieurs contributeurs. Il se charge de la livraison de courriers électroniques (courriels) et a été conçu comme une alternative plus rapide, plus facile à administrer et plus sécurisée que l'historique Sendmail.
Il est le serveur de courriel par défaut dans plusieurs systèmes de type UNIX, comme Mac OS X, NetBSD3, diverses distributions GNU/Linux, etc.

* Dovecot ( IMAP/POP3 )
Serveur IMAP et POP3 pour les systèmes d'exploitation Unix et dérivés, conçu avec comme premier but la sécurité.

# Eléments de configuration
- [ ] : Installation et configuration PostFix (DockerFile )
- [ ] : Installation et configuration Dovecot (DockerFile )
- [ ] : Définir un MX ( SOA )
- [ ] : Attribuer les adresses emails et leurs informations d'accès 
- [ ] : Mettre en place SpamAssassin
- [ ] : Tester le service