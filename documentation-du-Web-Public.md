# Organisation de la configuration du Web public
Les fichiers de configuration du web se trouvent ici: https://github.com/cyrilGrandjean/admin2/tree/dev/web
Ils sont organisés comme suit:
<br>
![](https://i.imgur.com/o4AKVFM.png)
<br>
Le dossier web contient deux dossiers un pour le site vitrine woodytoys contenant un fichier index.html et l'autre pour le site dynamique b2b woodytoys contenant un index.php. Dans le cas du site dynamique, il fait appel à une base de données MySQL qui est organisée comme suit:
<br>
![](https://i.imgur.com/R4IKFD4.png)
<br> 
# Organisation configuration apache
Nous avons modifié 2 fichiers de la configuration apache de base: le fichier apache2.conf et nous avons également rajouté un fichier pour la configuration des virtual hosts: sites_woody.conf.

Dans la configuration par défaut Apache, on retrouve également: 
ports.conf est le fichier de configuration qui définit quels sont les ports à l'écoute. Ceux-ci sont modifiables (dans notre cas ils ne l'ont pas été).
<br>
Les fichiers de configuration contenus dans les dossiers mods-enabled/, conf-enabled and sites-enabled/ contiennent les configurations qui gèrent les modules.    
Dans notre cas, nous avons modifié le dossier /sites-available. Dans ce dossier se trouve une configuration par défaut (000-default.conf) que nous avons désactivé à l'aide de la commande: a2dissite 000-default.conf.
Ensuite, nous avons créé un fichier de configuration sites_woody.conf que nous avons activé avec la commande: a2ensite sites_woody.conf.

# Organisation du contenu web(/var/www/html)
Pour le contenu web, nous avons créé 

/var/html/
|-- b2b
   |-- index.php
|-- site_statique
   |-- index.html

# Maintenance
## Procédure pour mettre à jour le(s) logiciel(s) serveur
### Mise à jour d’Apache
* sudo apt-get update
* sudo add-apt-repository ppa:ondrej/apache2 
### Mise a jour de Mysql
* sudo apt-get update
* sudo apt-get install mysql-server
## Procédure en cas d'ajout d'un nouvel utilisateur
* aller sur "http://b2b.l2-4.ephec-ti.be/"
* entrer son nom, son prénom et son sexe.
## Procédure en cas d'ajout d'une nouvelle page web
* Ajout d'un dossier dans admin2/web contenant un fichier "index" et sont extension (php, html, ...) qui contient le site.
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
# Troubleshooting
## Procédure et collecte d'information
Si le site venais à avoir des dysfonctionnements les éléments pour le débugger seraient:
* Logs: /var/log/apache2/access.log
* Logs: /var/log/apache2/error.log

### Procédure de test: 
Utilisé curl qui est un client utilisable en ligne de commande et qui permet de pouvoir envoyer des requêtes et ainsi obtenir une réponse

* curl "nom du domaine ou de l'ip du site à tester"

## Erreur fréquentes
* impossible de trouver/atteindre une ressource demandée par le virtual hosting