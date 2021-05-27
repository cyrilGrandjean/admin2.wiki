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
  - `10-mail.conf`
  - `10-master.conf`
  - `auth-sql.conf.ext`
  - `20-lmtp.conf`
  - `10-ssl.conf` 
# Maintenance
## Procédure pour mettre à jour le(s) logiciel(s) serveur
## Procédure en cas d'ajout d'un nouvel utilisateur
## Procédure en de départ d'un employé
# Troubleshooting
## Procédure et collecte d'information
## Erreur fréquentes