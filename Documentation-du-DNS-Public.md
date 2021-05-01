# Organisation des configurations
Les fichiers de configurations du DNS se trouvent [ici](https://github.com/cyrilGrandjean/admin2/tree/dev/DNS/bind)
Ils sont organisés de la manière suivante:
  - Le fichier de zone `db.l2-4.ephec-ti.be` contient les Ressource Records
  - Le fichier `named.conf` contrôle le comportement général de bind c'est le fichier de configuration principal
  - Le fichier `named.conf.options` précise toutes les options de configurations du serveur DNS    
  - Le fichier `named.conf.external` permet d'accepter les requêtes externes
# Maintenance
## Procédure pour mettre à jour le(s) logiciel(s) serveur
### Utiliser l'image la plus récente dans le Dockerfile ou utiliser le tag `:latest`
  * `FROM internetsystemsconsortium/bind9:9.16`
  * `FROM internetsystemsconsortium/bind9:latest`
### Reconstruire son Dockerfile
  * Ouvrir un terminal dans le dossier contenant le Dockerfile
  * `docker build -t "nom_image" .`
  * Créer le container sur base de cette image
  * `docker run --name "nom_container" -dp 53:53 "nom_image"`
## Procédure en cas d'ajout d'un nouvel utilisateur
## Procédure en de départ d'un employé
## Procédure en cas d'ajout d'une nouvelle page web
# Troubleshooting
## Procédure et collecte d'information
## Erreur fréquentes