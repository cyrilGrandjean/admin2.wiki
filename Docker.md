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

Pour chaque service nous avons aussi un Dockerfile qui va nous permettre de build tout d'un seul coup en modifiant des fichiers ou en ajoutant des packets
* [Dockerfile dns](https://github.com/cyrilGrandjean/admin2/blob/dev/DNS/Dockerfile)
* [Dockerfile database](https://github.com/cyrilGrandjean/admin2/blob/dev/database/Dockerfile)
* [Dockerfile web](https://github.com/cyrilGrandjean/admin2/blob/dev/web/Dockerfile)
* [Dockerfile mail](https://github.com/cyrilGrandjean/admin2/blob/Mail/Mails/Dockerfile)
* [Dockerfile voip](https://github.com/cyrilGrandjean/admin2/blob/VoIP/VOIP/Dockerfile)

## Liste de commandes utiles:
* Pour voir quels conteneurs sont lancés: `docker ps`.
* Pour construire toutes les images présentes dans le dock-compose: `docker-compose -p <COMPOSE_NAME> -f <COMPOSE_FILE> build`.
* Pour lancer un docker compose: `docker-compose -p <COMPOSE_NAME> -f <COMPOSE_FILE> up -d`.
* Pour restart un docker compose: `docker-compose -p <COMPOSE_NAME> -f <COMPOSE_FILE> restart`.
* Pour arrêter un docker compose: `docker-compose -p <COMPOSE_NAME> -f <COMPOSE_FILE> down`.
* Pour accéder au logs d'un conteneur: `docker logs <NOM_DU_SERVICE/ID_CONTAINER>`.
* Pour supprimer un container docker: `docker rm <ID_CONTAINER>`.
* Pour supprimer les images qui ne sont pas utilisées: `docker image prune`.
* Pour supprimer les volumes qui ne sont pas utilisées: `docker volume prune`.
## Remarque:
Tout changement fait sur un conteneur docker ne se répercute pas sur le Dockerfile, donc si vous voulez effectuer un changement sur une configuration du conteneur il faut le faire dans le Dockerfile. 