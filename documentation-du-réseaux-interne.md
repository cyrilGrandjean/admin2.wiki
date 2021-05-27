# Organisation des configurations
Les fichier de configuration du service interne se situe dans deux dossier:
- [web](https://github.com/cyrilGrandjean/admin2/tree/dev/web)
  ```
  web
  |--b2b
  |   |--index.php
  |--intranet
  |   |--index.php
  |--site_statique
  |   |--index.html
  |--Dockerfile
  |--apache2.conf
  |--sites_woody.conf
  ```
- [DNS](https://github.com/cyrilGrandjean/admin2/tree/dev/DNS)
  ```
  DNS
  |--bind
  |   |--db.l2-4.ephec-ti.be
  |   |--db.local
  |   |--named.conf
  |   |--named.conf.external
  |   |--named.conf.internal
  |   |--named.conf.log
  |   |--named.conf.options
  |--Dockerfile
  ```
# Maintenance
## Procédure pour mettre à jour le(s) logiciel(s) serveur
## Procédure en cas d'ajout d'un nouvel utilisateur
## Procédure en de départ d'un employé
## Procédure en cas d'ajout d'une nouvelle page web
# Troubleshooting
## Procédure et collecte d'information
## Erreur fréquentes