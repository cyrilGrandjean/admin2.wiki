# Besoins techniques
Le client désire utiliser un outil ERP pour la gestion des contacts clients, des commandes, des stocks et l’organisation de la production. L'ERP doit être accessible uniquement via le réseau interne.
Le client souhaite héberger deux sites web ainsi que l'ERP, un site vitrine statique (www.woodytoys.be) et un site dynamique destiné aux revendeurs (b2b.woodytoys.be)  

# Identification des Solutions possibles

## Descriptif des solutions possibles
1. Apache HTTP Server
Architecture basée sur des processus. Chaque requête créé un nouveau processus.
2. Nginx
Architecture basée sur des évenements. Plusieurs requêtes sont gérées par un thread au sein d'un processus.
3. IIS
4. Lighttpd

## Comparatif

  La performance de chaque serveur web a été mesurée par la vitesse de transfert de contenu statique au navigateur web. Nginx est environ 2.5x plus rapide qu'Apache, tout en consommant moins de mémoire. Cependant, pour le contenu dynamique, Nginix n'est pas capable de le traiter en interne comme Apache le fait. Le contenu dynamique est passé à un processus externe (ex: php-fpm) le contenu final sera renvoyé à Nginix. (Le serveur web peut délivrer du contenu dynamique si il est utilisé avec le protocole SCGI (Simple Common Gateway Interface) et le module FastCGI.)

  La sécurité des 2 serveurs web est excellente ils sont tout les 2 vastement utilisés.

  La Gestion du trafic correspond au nombre de connections par seconde que le serveur web est capable de gérer. Apache de part son architecture plus demandeuse en ressource est moins performant que Nginx.

  Apache et Nginx sont tous les deux disponibles sous Windows et toutes les versions Unix. Cependant Nginx est moins stable sous Windows.

  Apache est adaptable en fonction des besoins du clients. En effet, 60 modules officiels chargeable dynamiquement peuvent être installés, il en existe bien d'autre sur internet. Nginx ne fournit pas de modules officiels, il existe cependant des modules développé par des tiers, ceux-ci ne sont pas chargeable dynamiquement. Apache permet également aux utilisateurs non privilégié de créer une configuration supplémentaire par répertoire via des fichiers .htaccess. Cela permet aux utilisateurs de contrôler certains aspect de leur sites web sans modifier la configuration principale.

  De part sa popularité, la documentation disponible pour Apache est plus importante que Nginx.



 
| Serveur Web | Performance | Sécurité | Gestion du trafic | Plateforme    | Usage mémoire | Adaptable | Support  |
| ----------- | ----------- | -------- | ----------------- | ------------- | ------------- | --------- | -------- |
| Apache      | ****        | *****    | <10k connections  | Windows, Unix | ****          | *****     | *****    |
| Nginx       | *****       | *****    | >10k connections  | Windows, Unix | *****         | ****      | ****     |
| IIS         | *****       | *****    | ***               | Windows       | ***           | ***       | ****     |
| Lighttpd    | *****       | *****    | *****             | Windows, Unix | *****         | ****      | ***      |

## Choix de la solution et justification
# Éléments de configuration