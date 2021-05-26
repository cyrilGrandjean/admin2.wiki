# Organisation des configurations
Les fichiers de configurations du DNS se trouvent [ici](https://github.com/cyrilGrandjean/admin2/tree/dev/DNS/bind)
Ils sont organisés de la manière suivante:
  - Le fichier de zone `db.l2-4.ephec-ti.be` contient les Ressource Records ainsi que toutes informations relatives à la zone ciblée.
  - Le fichier `named.conf` contrôle le comportement général de bind c'est le fichier de configuration principal. Il regroupe les autres fichiers de configurations.
  - Le fichier `named.conf.options` précise toutes les options de configurations générales du serveur DNS.    
  - Le fichier `named.conf.external` gère la zone externe, il fait le lien entre le LAN 
# Maintenance
## Procédure pour mettre à jour le(s) logiciel(s) serveur
### Maintenance Bind
  * Commandes relatives à bind9
    - `service bind9 status`: permet de savoir si le service est actif ou non
    - `service bind9 start`: permet de lancer le service bind9
    - `service bind9 stop`: permet de stopper le service bind9
    - `service bind9 reload`: permet de relancer les configurations de bind9
    - `service bind9 restart`: permet de relancer le service en entier
  * Mise à jour de bind9
    - `service bind9 stop`: au préalable arrêter le service
    - `apt-get install --only-upgrade bind9`: permet de mettre à jour uniquement bind9
    - `service bind9 start`: démarrer le service bind9 
## Procédure pour rajouter un Ressource Record
  * Il faut la rajouter dans le fichier de zone correspondant et le lier à l'ip correspondante
   - `www     IN     A        192.168.30.3`
Le `IN` indique que le Ressource Record appartient à Internet .Le `A` spécifie que le Ressource Record fait référence à une ipv4, cette dernière est lié au serveur web `192.168.30.3`.
  * Il existe d'autres types de RR tel que les CNAME qui font correspondre un nom de domaine à un autre nom de domaine. 
# Troubleshooting
## Procédure et collecte d'information
  * `dig` permet de faire une requête à un résolveur DNS afin de voir si il répond
  * `curl` permet d'aller rechercher l'html d'un site en fonction de l'IP ou de son URL
  * `nmap` permet de vérifier quels ports sont ouverts
  * `named-checkzone` permet de vérifier que le fichier de zone est bien configuré renvoie OK en cas de succès 
     - `named-checkzone [nom de zone] [nom du fichier de zone]`
![bind_checkzone](https://i.imgur.com/6zIY2si.png)
  * le dossier `/log/bind/` contient des logs d'erreurs afin de récupérer des informations concernant des éventuelles erreurs. 
   - `queries.log` il contient des informations en rapport avec les requêtes. 
   - `securite.log` il contient des traces de demandes d'accès de la part des clients et de la sécurité.
   - `global.log` il contient le reste des informations générales de Bind.
   - `config.log` contient les informations relatives à la configuration.

## Erreurs fréquentes
  * Configurer le firewall pour laisser pour permettre l'accès au port 53.
     - Si le firewall est mal configuré il pourrait bloquer l'accès au port 53. 
  * Pas de délégation dans une zone mère.
     - Si la délégation n'est pas faite le résolveur ne trouvera pas le sous-domaine de l'entreprise et ne sera pas capable de résoudre le nom de domaine en adresse IP. La page web sera alors inaccessible.    