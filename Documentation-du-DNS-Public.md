# Organisation des configurations
Les fichiers de configurations du DNS se trouvent [ici](https://github.com/cyrilGrandjean/admin2/tree/dev/DNS/bind)
Ils sont organisés de la manière suivante:
  - Le fichier de zone `db.l2-4.ephec-ti.be` contient les Ressource Records ainsi que toutes informations relatives à la zone ciblée.
  - Le fichier `named.conf` contrôle le comportement général de bind c'est le fichier de configuration principal. Il regroupe les autres fichiers de configurations.
  - Le fichier `named.conf.options` précise toutes les options de configurations générales du serveur DNS.    
  - Le fichier `named.conf.external` gère la zone externe, il fait le lien entre le LAN 
# Maintenance
## Procédure pour mettre à jour le(s) logiciel(s) serveur
### Utiliser l'image stable la plus récente dans le Dockerfile
  * `FROM internetsystemsconsortium/bind9:9.16`
### Reconstruire son Dockerfile
  * Ouvrir un terminal dans le dossier contenant le Dockerfile
  * `docker build -t "nom_image" .`
  * Créer le container sur base de cette image
  * `docker run --name "nom_container" -dp 53:53 "nom_image"`
## Procédure en cas d'ajout d'une nouvelle page web
  * Il faut la rajouter dans le fichier de zone correspondant et le lier à l'ip correspondante
   - `www     IN     A        192.168.30.3`
le `www` est un préfixe (il peut être changé). Le `IN` indique que le Ressource Record appartient à Internet .Le `A` spécifie que le Ressource Record fait référence à une ipv4, cette dernière est lié au serveur web `192.168.30.3`.
  * Dans le cas où le préfixe est différent de `www` (b2b) mais le Ressource Record pointe toujours vers le web, il faudra faire pointer l'alias vers le canonical name (CNAME) www
   - `b2b     IN     CNAME    www`
# Troubleshooting
## Procédure et collecte d'information
  * `dig` permet de faire une requête à un résolveur DNS afin de voir si il répond
  * `curl` permet d'aller rechercher l'html d'un site en fonction de l'IP ou de son URL
  * `named-checkzone` permet de vérifier que le fichier de zone est bien configuré renvoie OK en cas de succès 
     - `named-checkzone [nom de zone] [nom du fichier de zone]`
![bind_checkzone](https://i.imgur.com/6zIY2si.png)
  * le dossier `/log/bind/` contient des logs d'erreurs afin de récupérer des informations concernant des éventuelles erreurs. 
   - `queries.log` il contient des informations en rapport avec les requêtes. 
   - `securite.log` il contient des traces de demandes d'accès de la part des clients et de la sécurité.
   - `global.log` il contient le reste des informations générales de Bind.
   - `config.log` contient les informations relatives à la configuration.

 
## Erreur fréquentes
  * Attention à la configuration du DNS si les fichiers de zone sont mal configurés, les sites n'agiront pas comme ils le devraient.