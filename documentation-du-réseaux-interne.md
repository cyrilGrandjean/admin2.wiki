# Organisation des configurations

Les fichier de configuration du service interne sont les suivants:

- [database](https://github.com/cyrilGrandjean/admin2/tree/dev/database)
  ```
  database
  |--woody.sql (script sql qui permet de générer tout les table de la base de donée)
  ```
- [web](https://github.com/cyrilGrandjean/admin2/tree/dev/web)
  ```
  web
  |--intranet
  |   |--index.php (site PHP du réseaux interne)
  |--Dockerfile (permet de lancer le service interne dans un docker)
  |--sites_woody.conf (possède tout les virtual host pour pouvoir avoir plusieurs site sur un même service)
  ```
- [DNS](https://github.com/cyrilGrandjean/admin2/tree/dev/DNS)
  ```
  DNS
  |--bind
  |   |--db.local (fichier de zone possédant tout les ressource record lier a la zone interne)
  |   |--named.conf ( fichier de base de configuration de bind)
  |   |--named.conf.internal (fichier de la configuration de la zone interne et de l’accès liste qui permet de de dire qu'elle réseaux a accès a cette zone)
  ```

# WEB interne

## Maintenance

### Procédure pour mettre à jour le(s) logiciel(s) serveur

Mettre a jour les logiciel pour le web interne equivaut a faire le faire sur le web publique
(
cfr [maintenance web publique](https://github.com/cyrilGrandjean/admin2/wiki/documentation-du-Web-Public#proc%C3%A9dure-pour-mettre-%C3%A0-jour-les-logiciels-serveur))

### Procédure en cas d'ajout d'une nouvelle page web

* Ajout d'un dossier dans admin2/web contenant un fichier "index" et sont extension (php, html, ...) qui contient le
  site.
* Dans le fichier admin2/web/Dockerfile rajouter une copie du site dans le fichier www d'apache
    - COPY ./"nom du site"/ /var/www/apache2/site-available
* mettre en place le VirtualHost pour le site:

  ```
        <VirtualHost *:80>
              ServerAdmin "addresse mail de l'admin"
              ServerName "nom du serveur"
              ServerAlias "nom du serveur plus www devant"
              DocumentRoot /var/www/html/"nom du site"
              ErrorLog ${APACHE_LOG_DIR}/error.log
              CustomLog ${APACHE_LOG_DIR}/access.log combined
              <Directory /var/www/html/"nom du site">
                      Options -Indexes +FollowSymLinks
                      AllowOverride All
              </Directory>
        </VirtualHost>```

## Troubleshooting

### Procédure et collecte d'information

Si le site venais à avoir des dysfonctionnements les élément pour le débuggé serais:

* Logs: /var/log/apache2/access.log
* Logs: /var/log/apache2/error.log

#### Procédure de test:

Utilisé curl qui est un client utilisable en ligne de commande et qui permet de pouvoir envoyer des requêtes et ainsi
obtenir une réponse

* curl "nom du domaine ou de l'ip du site à tester"

### Erreur fréquentes

* impossible de trouver/atteindre une ressource demandée par le virtual hosting il faut règlé cella en allant dans le
  fichier `sites_woody.conf` et aller vérifier si le virtual hosting est bien rédiger.

# DNS interne

## Maintenance

### Procédure pour mettre à jour le(s) logiciel(s) serveur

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

#### Procédure pour rajouter un Ressource Record

Il a été détaillé dans la page documentation du dns publique (
cfr [wiki DNS publique](https://github.com/cyrilGrandjean/admin2/wiki/documentation-du-DNS-Public#proc%C3%A9dure-pour-rajouter-un-ressource-record))

## Troubleshooting

### Procédure et collecte d'information

* `dig` permet de faire une requête à un résolveur DNS afin de voir si il répond
* le dossier `/log/bind/` contient des logs d'erreurs afin de récupérer des informations concernant des éventuelles
  erreurs.

- `queries.log` il contient des informations en rapport avec les requêtes.
- `securite.log` il contient des traces de demandes d'accès de la part des clients et de la sécurité.
- `global.log` il contient le reste des informations générales de Bind.
- `config.log` contient les informations relatives à la configuration.

### Erreurs fréquentes

* oublie de rendre visible le service bind accessible en ligne (erreur affichée est connection timed out; no server
  cloud be reached)

  Pour résoudre ce problème il suffit de rendre l'écoute sur le port 53 grâce a la ligne
  suivante `listen-on port 53 { any; };`

# Nouveau post utilisateur

## En cas d'ajout d'un utilisateur

L'utilisateur doit connaître L’IP du dns il faut donc lui donnée. L'utilisateur doit posséder tout les applications
relatif au service qu'il doit utiliser: lynx, curl, mutt, etc. L'utilisateur doit connaître la clé ca.crt pour faire
confiance au site interne. On doit donc lui donnée et la stocker dans ``/usr/local/share/ca-certificates/`` et exécuter
la commande suivante : `update-ca-certificate` pour que la clé soit prise en compte automatiquement. 

