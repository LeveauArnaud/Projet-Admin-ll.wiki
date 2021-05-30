# Identification des risques

1. DB accessible depuis l'extérieur
2. Droits utilisateurs sur la DB
3. Communication des données non sécurisée
4. Crash du serveur contenant le SGDB

# Contre-mesures contrant les risques identifiés

1. La DB communique uniquement en local avec les différentes sites web de l'entreprise. 
2. Restreindre l'accès à la DB et à certaines données en adéquation au rôle de l'employé dans l'entreprise. 
3. Utilisation de certificats SSL, pour chiffrer les données échangées.
4. Sauvegarde régulière du SGDB sur un second serveur ( redondance ).

# Choix des contre-mesures et justification.

1. Fermer le port de la DB vers l'extérieur, sinon une personne mal intentionnée ou ne faisant pas parti de l'entreprise pourrait avoir accès aux données sensible de celle-ci en utilisant un pare-feu. 
2. Les droits et permissions sur la DB doivent être différent pour chaque employé.
3. Il est indispensable de chiffrer les échanges de données ( données clients,Fournisseurs,employés,... ) afin que celles-ci ne soient pas interceptées lors de leurs transmissions par une personnes mal intentionnée.

