# Analyse de sécurité
La sécurisation du prototype s'axe autour de la sécurisation du serveur Woodytoys afin d'empêcher toute forme d'intrusion. 
* Les attaques brute force sont des attaques dont le but est de tester tous les mot de passe les plus communs (utilisation de listes) ou bien tester tous les caractères jusqu’à arriver au bon mot de passe.
* Vérifier que les ports de base de données (3306) soient fermés afin d'éviter que des personnes mal intentionnées mettent la main sur des informations sensibles.
* Effectuer des mises à jour des différents services de manière régulière. En effet, les mises à jour patchent entre autre des failles de sécurité qui ont été découvertes.   
# Contre-mesures mises en place
## Fail2BAN
Fail2Ban analyse les logs des différents services Woodytoys et s'en sert pour bloquer les IP qui font trop de requêtes dans un laps de temps trop court (ces paramètres sont configurables dans Fail2Ban). Il permettra d’empêcher les attaques de type brute force.
* Installer Fail2Ban: `apt-get install fail2ban`
* Configurer le fichier jail.local en fonction du nombre de jails que l'on souhaite par défaut le bantime équivaut à 1 jour.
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
* Vérifier le statut Fail2Ban: `sudo fail2ban-client status`
  - Cette commande indique le nombre de jail et un liste de celles-ci
* Pour avoir plus d'information sur une jail: `sudo fail2ban-client status sshd`
  - Cette commande va lister toutes les ip qui ont été bannies et les ip bannies actuellement 
* Pour unban une ip `unban <ip>` pour que ceci s'applique à toutes les ip `unban --all`
* Après avoir effectué des changements `sudo systemctl restart fail2ban` ou `sudo service fail2ban reload`
## IPtables
Iptables est le parefeu par défaut Debian.
* Installer la version permanente de iptables `sudo apt-get install iptables-persistent`
* Configurer le parefeu: `sudo nano /etc/iptables/rules.v4`
![](https://i.imgur.com/gOA6t9V.png)
![](https://i.imgur.com/rDahNH7.png)
## VPS
* Désactiver le root par défaut
* Désactiver la connexion par mot de passe et n'autoriser que les clés SSH (en cas de perte de celle-ci, la seule solution est de reset le VPS ou de le reboot en safe mode)
* Utiliser un utilisateur avec des accès restreints
* Changer le port d'accès du SSH (22) le nouveau port d'accès restera tout de même visible avec nmap
