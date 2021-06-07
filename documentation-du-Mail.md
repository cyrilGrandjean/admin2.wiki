# Organisation des configurations
Les fichiers sont organisés dans 3 dossiers différents suivant les configurations des 3 services:
* MySQL contient les fichiers de création des bases de données
  - `create-mail.sql`: création de la base de données et des tables
  - `data-woodymail.sql`: insertions des données
Les dossiers contiennent les configurations et le paramétrage de ces différents services.
* Postfix contient les fichiers de configurations afin de paramétrer le serveur smtp:
  - `main.cf`: fichier de configuration principal de Postfix dans lequel se retrouve le nom de domaine du serveur, les interfaces (inet interfaces) sur lesquelles le service doit écouter et les fichiers relatifs à la base de données ceux-ci doivent-être créé car ils n'existent pas par défaut:
     - `mysql-virtual-mailbox-domains.cf`
     - `mysql-virtual-mailbox-maps.cf`
  - `master.cf`: fichier contenant les processus qui servent à implémenter les différents services Postfix
* Dovecot contient les fichiers de configuration afin de paramétrer les serveur pop3/imap:
  - `dovecot.conf`: fichier principal de configuration dovecot, il inclut les autres fichiers de la configuration
  - `10-mail.conf`: fichier de configuration de la boite mail
  - `10-master.conf`: fichier de liaison entre postfix et dovecot
  - `auth-sql.conf.ext`: précise l'utilisation d'une base de données 
  - `10-ssl.conf`: fichier qui définit l'utilisation SSL
  - `dovecot-sql.conf.ext`: précise les informations de connexion à la base de données 
# Maintenance
## Procédure pour mettre à jour le(s) logiciel(s) serveur
* Mise à jour de Postfix
    - service postfix stop: au préalable arrêter le service
    - apt-get install --only-upgrade postfix: permet de mettre à jour uniquement postfix
    - service postfix start: démarrer le service postfix
* Mise à jour de Dovecot
    - service dovecot stop: au préalable arrêter le service
    - apt-get install --only-upgrade dovecot: permet de mettre à jour uniquement dovecot
    - service dovecot start: démarrer le service dovecot
## Procédure en cas d'ajout d'un nouvel utilisateur
* Insérer les données du nouvel utilisateur dans la base de données
  - `INSERT INTO `woodydb`.`users`(`id`, `domain_id`, `password`, `email`, `maildir`) VALUES ('x', '1', 'pswd', 'email', 'dir')`
## Procédure en de départ d'un employé
* Enlever les identifiants de l'ex employé de la base de données ainsi que son fichier
  - `DELETE FROM `woodydb`.`users` WHERE id='x'`
# Troubleshooting
## Procédure et collecte d'information
* Afin de vérifier que les différents services tournent:
  - `service postfix status`
  - `service dovecot status`
* Consultation des logs d'erreurs Dovecot
  - Pour trouver les logs d'erreurs de dovecot on peut utiliser la commande suivante: `doveadm log find` (le fichier de log se trouve dans /var/log/dovecot.log)
    * Pour lire les logs on peut utiliser la commande `doveadm log errors` ou lire le fichier `/var/log/dovecot.log`
* Consultation des logs d'erreurs Postfix
    - Les logs d'erreurs de Postfix se trouvent dans `/var/log/mail.log`
## Erreurs fréquentes
* Il se peut que le FAI bloque par défaut le protocole SMTP. 
  - Dans ce cas, le protocole sera bloqué et les mails n'arriveront pas. Pour le résoudre, il faut l'activer dans les paramètres du routeur.
* Lors des tests vers des adresses mails extérieures, il se peut que les mails aillent dans le dossier spam.
  - Après avoir signalé le message comme non-spam, les mails devraient être accessible depuis la boite de réception principale.
* Le fichier Postfix `mysql-virtualbox-mailbox-maps.conf` ce qui permet à postfix de mapper les adresses mail depuis la database. Si ce-dernier est mal configuré:
  - Le service ne parviendrai pas à lier le message et l'adresse mail, l'envoyeur du mail serait en non identifié, no-reply il serait impossible de lui répondre.   
* Le fichier Postfix `mysql-virtualbox-mailbox-domains.conf` permet à postfix de faire le lien avec le nom de domaine. Si ce dernier est mal configuré:
  - Il ne pourra pas utilisé le domaine (l2-4.ephec-ti.be), l'adresse de l'envoyeur du mail sera définie par ce qui est configuré dans le fichier `generic` (no-reply@l2-4.ephec-ti.be).
* Le fichier Dovecot 10-mail.conf si mal configuré Dovecot ne fera pas le lien avec les données des boites mails.
  - L'utilisateur ne trouvera pas ses mails car l'adresse destinataire ne sera pas délivrable.
* Le fichier Dovecot 10-master.conf si le fichier est mal configuré.
  - Il ne peut pas y avoir de communication entre Postfix et Dovecot les services ne fonctionneront pas. 

