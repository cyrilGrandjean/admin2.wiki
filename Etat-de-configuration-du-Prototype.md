# Bonne Pratique 
## Branche git
* Branche ````XXXX``` pour faire la configuration par exemple du service interne et ensuite la merge quand elle sera fini dans ```dev```
* Branche ```dev``` où l'on place les configurations quand elles sont fonctionnelle

# Commit
Au niveau des commit nous avons décidé de faire de petits commits qui décrive les changements apporté. Mais si le commit en lui même n'explique pas asser bien les changements, une description peut être rajouté.

# structure wiki
Pour le wiki nous avons une side barre reprenant les différents services avec leur analyses, leur état de configurations, leur documentations et leur sécurisations

# automatisme
Le dockercompose: permet de pouvoir lancer tout les conteneurs dans un reseau privé
makefile: permet de pouvoir lancer simplement certaine commande (ex: "make build" permet de faire la commande "docker-compose -p admin2dc -f docker-compose.yml build")

# Hiérarchie
Pour ce qui est de la hiérarchie des différent micro-service, nous avons décidé de tous les regroupés dans un seul dossier, pour chaque service, (nous avons par exemple le dossier web qui reprend le b2b, l'intranet, le site_statique, le Dockerfile, apache2.conf, sites_woody.conf)

# Méthode de développement suivie
## Déroulement
* Tout d'abort nous créons une branche dans le github, nous travaillons sur celle-ci et quand celle si est bien configuré nous la mergeons dans la branche dev
* Depuis la branche dev nous pouvons alors faite un pull sur le vps de cyril pour l'implémenter dessus.

## Docker
Nous avons décidé pour Docker de séparer chaque service de notre réseau en différent contanaire 

# État d'avancement et de fonctionnement de prototype

|             | Analyse | Etat de configuration | Documentation | Sécurisation  |
| ----------- | ------- | --------------------- | ------------- | ------------- |
| DNS Public  | :heavy_check_mark: le 06/04 | :heavy_check_mark: le 20/04 | :x: | :x: |
| Web Public | :heavy_check_mark: le 27/03 | :heavy_check_mark: le 22/04 | :x: | :x: |
| Réseaux Interne | :x: | :x: | :x: | :x: |
| Mail | :heavy_check_mark: le 06/04 | :x: | :x: | :x: |
| Réseaux Interne | :heavy_check_mark: | :x: | :x: | :x: |
| VoIP | :heavy_check_mark: le 06/04 | :x: | :x: | :x: |
| Prototype | :x: | :x: | :x: | :x: |
| Schéma | :heavy_check_mark: le 11/05 | :x: | :x: | :x: |

# Organisation du travail
Dans l'emsemble du travail, nous étions très souvent en appels vocals à deux ou à trois, mais quand cela n'était pas possible ou que nous voulions avancer à d'autres moment, nous pouvions nous envoyer des messages si nous avions des questions. 
Pour ne pas nous géné nous avons très vite défini un système de branche github pour ne pas nous géner dans notre travails.
Cette méthode de travail nous a à tous les trois convenus et nous l'avons garders tout le long du projet sans nécéssairement apporté de réel modification. 