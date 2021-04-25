# Besoins techniques
Le client désire une solution afin d'implémenter 2 sites web, un site web vitrine statique (www.woodytoys.be) et un site web dynamique pour les revendeurs (b2b.woodytoys.be). Le client fournit les sites à héberger, les langages backend utilisés par Woodytoys sont PHP et MySQL.

## Identifications des besoins
- Configuration d'une base de données (MySQL)
- Configuration d'un serveur web pour la compatibilité avec PHP
- Mise en place d'un site statique vitrine
- Mise en place d'un site dynamique communiquant avec une base de données pour les clients b2b 
# Identification des Solutions possibles

## Descriptif des solutions possibles

**Pour le serveur web:**
1. Apache HTTP Server
Architecture basée sur des processus. Chaque requête créé un nouveau processus.
2. Nginx
Architecture basée sur des évènements. Plusieurs requêtes sont gérées par un thread au sein d'un processus.
3. IIS
Architecture basée sur le traitement de requête. Chaque requête créé un nouveau processus.



## Comparatif

  La performance de chaque solution web a été mesurée par la vitesse de transfert de contenu statique au navigateur web. Nginx est environ 2.5x plus rapide qu'Apache, tout en consommant moins de mémoire et Apache est plus rapide qu'IIS et consomme moins de ressource que le serveur windows. Cependant, pour le contenu dynamique, Nginix n'est pas capable de le traiter en interne comme Apache le fait. Le contenu dynamique est passé à un processus externe (ex: php-fpm) le contenu final sera renvoyé à Nginix. (Le serveur web peut délivrer du contenu dynamique si il est utilisé avec le protocole SCGI (Simple Common Gateway Interface) et le module FastCGI.)

  La sécurité des 3 serveurs web est excellente ils sont tout les 3 vastement utilisés. Ils représentent à eux 3 plus de 75% de l'utilisation des serveurs web. Apache (34.3%) Nginx (33.7%) IIS (7.1%) selon les chiffres de W3Techs.

  La Gestion du trafic correspond au nombre de connections simultanés que le serveur web est capable de gérer. Apache de part son architecture plus demandeuse en ressource est moins performant que Nginx. L'architecture d' Information Internet Service ne lui permet pas de rivaliser avec Apache.
 
  Apache et Nginx sont tous les deux disponibles sous Windows et toutes les versions Unix. Cependant Nginx est moins stable sous Windows. IIS n'est disponible que sous Windows et à été développé en vue de travailler avec le framework .NET et la database MSSQL.

  Apache est adaptable en fonction des besoins du clients. En effet, 60 modules officiels chargeable dynamiquement peuvent être installés, il en existe bien d'autre sur internet. Nginx ne fournit pas de modules officiels, il existe cependant des modules développé par des tiers, ceux-ci ne sont pas chargeable dynamiquement. Apache permet également aux utilisateurs non privilégié de créer une configuration supplémentaire par répertoire via des fichiers .htaccess. Cela permet aux utilisateurs de contrôler certains aspect de leur sites web sans modifier la configuration principale.

  De part leur popularité et le fait qu'il soit open-source, Apache et Nginx sont fortement documenté. De son côté, le support d'IIS n'est fourni que par Microsoft. 

  Apache et Nginx peuvent fonctionner ensemble, Nginx serai configuré comme un reverse proxy afin de protéger le serveur Apache.



 
| Serveur Web | Performance | Sécurité | Gestion du trafic | Plateforme    | Usage mémoire | Adaptable | Support  |
| ----------- | ----------- | -------- | ----------------- | ------------- | ------------- | --------- | -------- |
| Apache      | ****        | *****    | <Nginx            | Windows, Unix | ****          | *****     | *****    |
| Nginx       | *****       | *****    | >Apache           | Windows, Unix | *****         | ****      | ****     |
| IIS         | ***         | *****    | <Apache           | Windows       | ***           | ***       | ***      |


## Choix de la solution et justification
 
  Nous avons choisi de nous orienter vers Apache. L'hébergeur web est parfait pour Woodytoys. Les différents sites web de l'entreprise sont codés en HTML/CSS (statique) et PHP/MySQL (dynamique). Apache n'a aucun problème à traiter du PHP en interne. L'hébergeur web dispose de 3 manières différentes d'interactions avec Apache:
- 1) Comme un module, cela implique de lier l'interpréteur PHP à une librairie de "hooks" (ces derniers agissent comme des fonctions) publiée par Apache (mod-php)

- 2) CGI (Common Gateway Interface) est une API qui permet la communication entre le serveur web et le programme. Apache démarre une nouvelle instance de l'interpréteur pour chaque nouvelle requête. Remplacé par SCGI ou FastCGI car CGI présente de gros risques de sécurité et nécessite donc une attention particulière.

- 3) FastCGI un seul processus est créé. L'API a été conçue pour réduire le temps d'interaction entre le serveur web et le programme. (php-fpm)   

  Apache est parfaitement adéquat pour la gestion du trafic sur le site de Woodytoys. Il fournira un hébergement stable, rapide d'accès et performant.

  De part ses nombreux modules, Apache peut être configuré dynamiquement selon les besoins de Woodytoys.

  Enfin, Apache est très bien sécurisé ce qui en fait aujourd'hui l'hébergeur web le plus utilisé au monde.

# Éléments de configuration

- [ ] Configurer Apache pour l'hébergement d'un site statique (vitrine)
- [ ] Configurer Apache pour l'hébergement du site dynamique B2B
 - [ ] Créer la base de données et établir le lien avec le site B2B
 - [ ] Configurer le module Apache mod-php pour la gestion des interactions entre le serveur et php 
- [ ] ***Bonus:** Configurer Nginx comme reverse proxy*
 