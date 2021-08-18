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

### mise en place

Installation du fail2ban sur le vps.

```sudo apt install fail2ban```

Il faut aller ajouter le fichier jail.local dans l'emplacement suivant `/etc/fail2ban/`

jail.local (fichier de configuration pour le activer le fail2ban pour un service)
```
[DEFAULT]
bantime = 1d


[sshd]
enabled = true

[asterisk]
enabled = true
banaction = docker-action
action = %(action_)s

[apache]
enabled = true
banaction = docker-action
action = %(action_)s
filter = apache-auth
logpath = /var/log/apache/access.log

[apache-noscript]
enable = true
banaction = docker-action
action = %(action_)s
logpath = /var/log/apache/error.log

[apache-overflows]
enable = true
banaction = docker-action
action = %(action_)s
logpath = /var/log/apache/error.log

[apache-badbots]

enabled  = true
banaction = docker-action
action = %(action_)s
filter   = apache-badbots
logpath  = /var/log/apache*/*error.log

[apache-nohome]

enabled  = true
banaction = docker-action
action = %(action_)s
filter   = apache-nohome
logpath  = /var/log/apache*/*error.log
maxretry = 2

[php-url-fopen]

enabled = true
banaction = docker-action
action = %(action_)s
filter  = php-url-fopen
logpath = /var/log/apache*/*access.log
```

Il faut aller ajouter le fichier docker-action.conf dans l'emplacement suivant `/etc/fail2ban/action.d`

docker-action.conf (action qui permet de ban une ip correctement)

```
[Definition]
 
actionstart = iptables -N f2b-wplogin
              iptables -A f2b-wplogin -j RETURN
              iptables -I FORWARD -j f2b-wplogin
 
actionstop = iptables -D FORWARD -j f2b-wplogin
             iptables -F f2b-wplogin
             iptables -X f2b-wplogin
 
actioncheck = iptables -n -L FORWARD | grep -q 'f2b-wplogin[ \t]'
 
actionban = iptables -I f2b-wplogin 1 -s <ip> -j DROP
 
actionunban = iptables -D f2b-wplogin -s <ip> -j DROP
```
Fail2ban doit lire des fichiers de logs.
Dans notre cas, nous utilisons un volume docker pour extraire les logs du containers
```
volumes:
            - '/var/log/apache/messages:/var/log/asterisk/messages'
```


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