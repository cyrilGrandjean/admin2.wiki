# Analyse de sécurité

## Attaque DOS ou DDOS

### Risque

Denial of Services (DoS): attaque consistant à surcharger un serveur afin de rendre les services indisponible aux
utilisateurs légitimes.

Distributed Denial of Service (DDoS): attaque d'un grand nombre d'adresses IP différentes afin de surcharger un serveur
et de le rendre inutilisable.

### Contre mesure

Utiliser un fail2ban qui va éviter les attaques brut-force. Fail2ban consiste a analyser un fichier de log et de voir si
il y a des comportements suspect. Lorsqu'il remarques un comportement suspect, il va récupérer L’IP de l’hôte de se
comportement et la bannir pendant un temps définit

## HTTPS non configurer

### Risque

Le protocole HTTP envoie les données en clair sur le réseau, et donc n'importe quel dispositif peut voir les requêtes.

### Contre mesure

Mise en place d'un reverse proxy. Nous allons utiliser caddy qui permet de gérer les certificats et de les mettre à jour
automatiquement. Dans notre cas nous allons l'installer via un container docker. Le fichier de configuration de caddy
est le suivant: 

Caddyfile

```
www.l2-4.ephec-ti.be, b2b.l2-4.ephec-ti.be {
    reverse_proxy 192.168.30.3:80
}
```

Le dockerfile est le suivant:

```dockerfile
FROM caddy:2.3.0-alpine

COPY ./Caddyfile /etc/caddy/Caddyfile
```

## SQL Injection

### Risque

Le but étant d'injecter une version modifier du codes SQL dans le flux de données de la cible. Cela permet d'agir sur la
base de donnée sans y a voir véritablement accès. Il peuvent donc se rajouter en tant qu'administrateur et donc de prend
le contrôle de la base de donnée.

### Contre mesure

La mise en place d'un PDO permet d’empêcher les injections SQL. PDO constitue une couche d'abstraction qui intervient
entre l'application PHP et un système de gestion de base de données (SGDB) tel que MySQL, PostgreSQL ou MariaDB par
exemple. La couche d'abstraction permet de séparer le traitement de la base de données proprement dite.

## Droit de Database

### Risque

Le site web possède des droits d'accès a la DB. L'attaquant vas prendre le droit du site web et agir sur la base de
donnée.

### Contre mesure

Restreindre les droits du site a simplement aller chercher des données dans la DB et de pouvoir modifier seulement
certaine table.

le port de la base de donnée n'est pas accessible depuis l extérieure.

`nmap -p 3306 135.125.101.209`
résultat
```
	PORT     STATE  SERVICE

	3306/tcp closed mysql
```

# Source

* https://stackoverflow.com/questions/60174/how-can-i-prevent-sql-injection-in-php
* https://fr.wikipedia.org/wiki/PHP_Data_Objects