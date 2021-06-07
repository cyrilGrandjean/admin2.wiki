# Analyse de sécurité

## Spam / DoS

### Risque

Un attaquant peut faire des appels non désirés ou même faire un déni de service.

### Contre-mesures

Mise en place d'un fail2ban. Il permet de bannir une ip si elle fait trop de tentative de connexion.

Sécurité pour Asterisk™ (SecAst™) est un système de détection et de prévention des fraudes et des intrusions conçu
spécifiquement pour protéger les systèmes téléphoniques basés sur Asterisk SecAst utilise une VARde techniques et de
bases de données propriétaires pour détecter les tentatives d’intrusion, arrêter les attaques en cours et prévenir de
futures attaques. En outre, SecAst utilise des techniques avancées pour détecter les informations d’identification
valides qui ont été divulguées / compromises et sont abusés, et utilise des algorithmes heuristiques pour apprendre le
comportement de l’attaquant. Lors de la détection de fraude ou d’attaque, SecAst peut déconnecter les appels et/ou
bloquer l’attaquant Asterisk au niveau du réseau.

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
            - '/var/log/asterisk/messages:/var/log/asterisk/messages'
```

## Interception d'appels important.

### Risque

Quelqu'un pourrait intercepter le flux de communication et soutirer des informations importante de l entreprise.

### Contre-mesures

Chiffrer la communication. Il est possible de chiffrer la communication entre deux utilisateurs d'asterisk. Pour cela il
faut activer le chiffrement dans le fichier `sip.conf`

```
tlsenable=yes
tlsbindaddr=0.0.0.0
tlscertfile=/etc/asterisk/keys/asterisk.pem
tlscafile=/etc/asterisk/keys/ca.crt
```

ensuite il faut rajouter `transport=tls` dans la configuration des utilisateurs:

```
[malcolm]
type=peer
secret=malcolm ;note that this is NOT a secure password
host=dynamic
context=local
dtmfmode=rfc2833
disallow=all
allow=g722
transport=tls
```

Dans le ficher `sip.conf`, dans la section `[general]` Il faut mettre:

```
[general]
... 
context=bogus 
allowguest=no 
alwaysauthreject=yes 
...
```
puis ensuite définir le contexte `bogus` comme un contexte vide.
Cela empêche les attaquants de découvrir les extensions installées sur Astérisk et de refuser les comptes anonymes.

## Accès à un compte utilisateur
### Risque
L'attaquant prend le contrôle d'un poste utilisateur et peut se faire passer pour l'entreprise.
### Mise en place
Chaque post utilisateur possède un mots de passe fort qui dois se faire changer 1 fois par mois.


#### source:

* https://www.digitalocean.com/community/tutorials/how-to-protect-ssh-with-fail2ban-on-ubuntu-14-04
* https://wiki.archlinux.org/title/fail2ban
* https://wiki.archlinux.org/title/Systemd#Using_units
* https://www.the-lazy-dev.com/en/install-fail2ban-with-docker/
* https://blog.malandra.be/comment-configurer-fail2ban-pour-votre-serveur-asterisk/
* https://telium.io/fr/securite-pour-asterisk/