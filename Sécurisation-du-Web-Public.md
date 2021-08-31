# Analyse de sécurité
[video presentation](https://ephec-my.sharepoint.com/:v:/g/personal/he201803_students_ephec_be/ERhct7JQskhFrv9CvQvCGcMBvfpsUH0RlGe1o783nbWNHg?e=uBrlJY)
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

[caddy]
enable = true
port = http,https
banaction = docker-action
action = %(action_)s
filter = caddy
logpath = /var/log/access.log
maxretry = 20
findtime = 1
```

Il faut ajouter un filtre dans le dossier `/etc/fail2ban/filtre.d`

`caddy.conf` filtre qui gère la regex pour obtenir L’IP a bannir.
```
    [Definition]

    failregex = ^<HOST>\s
```


Il faut aller ajouter le fichier docker-action.conf dans l'emplacement suivant `/etc/fail2ban/action.d`

`docker-action.conf` (action qui permet de ban une ip correctement)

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
            - '/var/log/access.log:/var/log/access.log'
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
La base de donnée est accessible de l extérieur du serveur et donc accessible par tout le monde
### Contre mesure

le port de la base de donnée n'est pas accessible depuis l extérieure.

`nmap -p 3306 135.125.101.209`
résultat
```
	PORT     STATE  SERVICE

	3306/tcp closed mysql
```


### Risque
Le site web possède tous les droits d'accès a la DB. L'attaquant va prendre le droit du site web et agir sur la base de
donnée.

### Contre mesure
Restreindre les droits du site a simplement aller chercher des données dans la DB et de pouvoir modifier seulement
certaine table.

Pour restreindre les droits on doit créer un utilisateur dans [woody.sql](https://github.com/cyrilGrandjean/admin2/blob/dev/database/woody.sql).
On rajoute donc les lignes suivantes dedans :
```
CREATE USER 'userweb'@192.168.10.2 IDENTIFIED BY 'motdepasse'; -- mdp à changer

# Donner des permissions à l'utilisateur
GRANT SELECT ON 'clients' TO 'userweb'@192.168.10.2;
GRANT INSERT ON 'clients' TO 'userweb'@192.168.10.2;


GRANT SELECT ON 'commandes' TO 'userweb'@192.168.10.2;
GRANT INSERT ON 'commandes' TO 'userweb'@192.168.10.2;
```

On doit aussi modifier le fichier [index.php](https://github.com/cyrilGrandjean/admin2/blob/dev/web/b2b/index.php) pour qu'il utilise l'utilisateur que l'on vient de créer:

```
<?php
try { 
    // insérer le nom d'utilisateur ou il est noté 'userweb'
    // insérer le mots de passe, de l'utilisateur utilisé, ou il est noté 'motdepasse'
    $objetPdo = new PDO('mysql:host=192.168.10.2;dbname=woody;charset=utf8', 'userweb', 'motdepasse');
    echo "connect OK";
    $pdoStat = $objetPdo->prepare('SELECT * FROM clients');
    $request = $pdoStat->execute();
    $clients = $pdoStat->fetchAll();

} catch (PDOException $e) {
    echo $e;
}
?>
...
```

### Risque
Le serveur web possède tous les droits sur chaque fichier. Donc si le serveur est corrompu par quelqu'un il peut faire ce qu'il veut sur le serveur.
### Contre mesure
Nous allons modifier les permissions des fichiers et des répertoires.

On ajoute un groupe pour le site A :
```
groupadd www-site-a
```
On fait de même pour le site B :
```
groupadd www-site-b
```
On ajoute le groupe www-site-a à l’utilisateur A :
```
usermod -a -G www-site-a usera
```
On ajoute le groupe www-site-b à l’utilisateur B :
```
usermod -a -G www-site-b userb
```

On change les permissions de tous les fichiers et répertoires récursivement pour chaque site :
```
chown -R root:www-site-a /var/www/site-a
chown -R root:www-site-b /var/www/site-b
```
Tous les répertoires doivent avoir les droits 1775 :
* seul le root et utilisateur peuvent supprimer les fichiers
* utilisateur : peut lire écrire exécuté.
* groupe : peut lire écrire exécuté.
* public : seulement en lecture et exécution.
```
find /var/www -type d -exec chmod 2775 {} +
```
Tous les fichiers doivent être en 664 :
* utilisateur : peut lire écrire.
* groupe : peut lire écrire.
* public : seulement en lecture.
```
find /var/www -type f -exec chmod 0664 {} +
```


# Source

* https://stackoverflow.com/questions/60174/how-can-i-prevent-sql-injection-in-php
* https://fr.wikipedia.org/wiki/PHP_Data_Objects
* https://tech.feub.net/2014/06/permissions-des-fichiers-et-repertoires-dun-serveur-web/