# Bonnes Pratiques
## Branche git
* Branche ```XXXX``` pour faire la configuration par exemple du service interne et ensuite la merge quand elle sera finie dans ```dev```
* Branche ```dev``` où l'on place les configurations quand elles sont fonctionnelles

# Commit
Au niveau des commit nous avons décidé de faire de petits commits qui décrivent les changements apportés. Mais si le commit en lui-même n'explique pas assez bien les changements, une description peut être rajoutée.

# structure wiki
Pour le wiki nous avons une sidebar reprenant les différents services avec leurs analyses, leur état de configurations, leurs documentations et leurs sécurisations

# automatisme
Le dockercompose: permet de pouvoir lancer tous les conteneurs dans un réseau privé
makefile: permet de pouvoir lancer simplement certaines commandes (ex: "make build" permet de faire la commande "docker-compose -p admin2dc -f docker-compose.yml build")

# Hiérarchie
Pour ce qui est de la hiérarchie des différent micro-service, nous avons décidé de tous les regrouper dans un seul dossier, pour chaque service, (nous avons par exemple le dossier web qui reprend le b2b, l'intranet, le site_statique, le Dockerfile, apache2.conf, sites_woody.conf)

# Méthode de développement suivie
## Déroulement
![shema déroulement](https://github.com/cyrilGrandjean/admin2/blob/WIKI/déroulement_schèma.PNG)
* Nous commençons d'abord par travailler en local grâce à une branche github que nous créons sur base de la branche dev. De plus, pour les différents services nous avons un container docker pour pouvoir simuler ceux-ci.
* Ensuite nous testons en local le fonctionnement, nous allons ensuite pouvoir merge la branche créée dans la branche dev.
* Depuis la branche dev nous pouvons alors faire un pull sur le vps de Cyril pour l'implémenter dessus. Ce vps permet de pouvoir simuler les serveurs et de contenir les configurations.

## Docker
Nous avons décidé pour Docker de séparer chaque service de notre réseau en différent containers 

## État d'avancement et de fonctionnement de prototype

|             | Analyse | Etat de configuration | Documentation | Sécurisation  |
| ----------- | ------- | --------------------- | ------------- | ------------- |
| DNS Public  | :heavy_check_mark: le 06/04 | :heavy_check_mark: le 20/04 | :x: | :x: |
| Web Public | :heavy_check_mark: le 27/03 | :heavy_check_mark: le 22/04 | :x: | :x: |
| Réseaux Interne | :x: | :x: | :x: | :x: |
| Mail | :heavy_check_mark: le 06/04 | :x: | :x: | :x: |
| VoIP | :heavy_check_mark: le 06/04 | :x: | :x: | :x: |
| Prototype | :x: | :x: | :x: | :x: |
| Schéma | :heavy_check_mark: le 11/05 | -- | -- | -- |

# Organisation du travail
Dans l'ensemble du travail, nous étions très souvent en appels vocaux à deux ou à trois, mais quand cela n'était pas possible ou que nous voulions avancer à d'autres moment, nous pouvions nous envoyer des messages si nous avions des questions. 

Pour ne pas nous gêner nous avons très vite défini un système de branche github pour ne pas nous gêner dans notre travail.
Cette méthode de travail nous a à tous les trois convenus et nous l'avons gardé tout le long du projet sans nécessairement apporter de réelles modifications.

Pour ce qui est du travail en lui-même, nous nous disions que nous aurions dû nous mettre à travailler sur le projet plus tôt, car beaucoup de choses ont été faite un peu dans la précipitation, ce qui n'est pas toujours bon pour un projet et donc certaine partie aurait pu être plus poussée ou mieux faites.

Nous avons aussi parfois commencé à travailler sur un service ou sur une partie d'un travail qui dépendait directement d'un autre alors que celui-ci n'était pas encore fini ou pas encore commencé. Ce qui nous a mis quelque bâton dans les roues.

Donc la prochaine fois nous pourrions peut-être mettre en place un fil conducteur pour savoir ce qu'il fallait faire en priorité et ne pas commencer des choses qui ne peuvent pas être finalisées sans une autre.
