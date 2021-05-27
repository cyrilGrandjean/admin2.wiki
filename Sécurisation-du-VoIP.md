# Analyse de sécurité
## Risques
 1) Spam / DoS. Un attaquant peut faire des appels non désirés ou même faire un déni de service.
 2) Interception d'appels important.
 3) Utilisation d'une extension Asterix contenant un bug peut résulter en un accès à un shell distant.
 4) Les appels internationaux peuvent résulter à des coûts pour l'entreprise. C'est une fonctionnalité appelée le Reverse Call.
 5) Accès à un compte utilisateur: l'attaquant pourra alors passer des appels en se faisant passer pour l'entreprise.
## Contre-mesures mises en place
 - Changer les mots de passe par defaut et mettre des mots de passe fort.
 - configurer le contexte par default dans un fichier 'extension.conf' vide.
 - mise en place d'un firewall peut empêcher certains Dos et spam.
 - mise en place d'un fail2ban pour empêcher les comportement attaquants.


#### source:
* https://www.digitalocean.com/community/tutorials/how-to-protect-ssh-with-fail2ban-on-ubuntu-14-04
* https://wiki.archlinux.org/title/fail2ban
* https://wiki.archlinux.org/title/Systemd#Using_units
* https://www.the-lazy-dev.com/en/install-fail2ban-with-docker/
* https://blog.malandra.be/comment-configurer-fail2ban-pour-votre-serveur-asterisk/