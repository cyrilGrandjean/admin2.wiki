# Docker:

Dans le cadre du projet, afin de le simuler, nous avons créer des Dockerfile. Ils sont utilisés dans le [docker compose](https://github.com/cyrilGrandjean/admin2/blob/dev/docker-compose.yml).

Pour créer un service nous procédons de cette façon
```
services:
    "nom du service":
        build: ./database
        container_name: "nom du container"
        dns: "ip du DNS"
        networks:
            entreprise:
                ipv4_address: "ip dans l'entreprise"
```

Pour créer un utilisateur nous procédons de cette façon 
```
    "nom de l'utilisateur":
        build: ./employes/default //va chercher les commandes pour l'utilisateur
        container_name: "nom du container"
        stdin_open: true
        dns: "ip du DNS"
        networks:
            entreprise:
                ipv4_address: "ip dans l'entreprise"
        volumes: 
            - /home/cyril/certificate/ca.crt:/usr/local/share/ca-certificates/ca.crt
```

et au final voici notre fichier 

[docker compose](https://github.com/cyrilGrandjean/admin2/blob/dev/docker-compose.yml)

Nous avons rédigé un Dockerfile qui structure chaque service, lesquels sont compilé dans un docker-compose   
* [Dockerfile dns](https://github.com/cyrilGrandjean/admin2/blob/dev/DNS/Dockerfile)
* [Dockerfile database](https://github.com/cyrilGrandjean/admin2/blob/dev/database/Dockerfile)
* [Dockerfile web](https://github.com/cyrilGrandjean/admin2/blob/dev/web/Dockerfile)
* [Dockerfile mail](https://github.com/cyrilGrandjean/admin2/blob/Mail/Mails/Dockerfile)
* [Dockerfile voip](https://github.com/cyrilGrandjean/admin2/blob/VoIP/VOIP/Dockerfile)

## Liste de commandes utiles:
* Pour voir quels containers sont lancés: `docker ps`.
* Pour construire toutes les images présentes dans le docker-compose: `docker-compose -p <COMPOSE_NAME> -f <COMPOSE_FILE> build`.
* Pour lancer le docker compose: `docker-compose -p <COMPOSE_NAME> -f <COMPOSE_FILE> up -d`.
* Pour restart le docker compose: `docker-compose -p <COMPOSE_NAME> -f <COMPOSE_FILE> restart`.
* Pour arrêter le docker compose: `docker-compose -p <COMPOSE_NAME> -f <COMPOSE_FILE> down`.
* Pour accéder aux logs d'un conteneur: `docker logs <NOM_DU_SERVICE/ID_CONTAINER>`.
* Pour supprimer le container docker: `docker rm <ID_CONTAINER>`.
* Pour supprimer les images qui ne sont pas utilisées: `docker image prune`.
* Pour supprimer les volumes qui ne sont pas utilisées: `docker volume prune`.
## Remarque:
Tout changement ne peut s'effectuer que par un Dockerfile. Les changements effectués directement dans les containers ne persisteront pas lors du redémarrage du service.   