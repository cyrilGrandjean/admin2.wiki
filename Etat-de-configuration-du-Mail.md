# Etat de fonctionnement
## Configuration
 - [x] configuration Postfix
   - [x] création des différentes boites mails
 - [x] configuration Dovecot
 - [x] configuration mysql
   - [x] création des utilisateurs via une base de données
## Fonctionnalités
 - [x] Envoi de mails en interne (l2-4.ephec-ti.be -> l2-4.ephec-ti.be)
 - [x] Envoi de mails vers l'extérieur (l2-4.ephec-ti.be -> gmail.com)
 - [x] Réception de mails en interne (l2-4.ephec-ti.be -> l2-4.ephec-ti.be)
 - [ ] Réception de mails venant de l'extérieur (gmail.com -> l2-4.ephec-ti.be)
    - Troubleshooting
      - les logs de docker et des services n'indiquent rien d'anormal
      - gmail ne nous indique pas qu'il ne trouve pas l'adresse l2-4.ephec-ti.be
      - nous avons pensé à une mauvaise configuration de Postfix (main.cf) cependant après plus amples investigations sur internet et auprès de nos camarades ils semblerait que le problème ne se situe pas dans la configuration du fichier main.cf 
      - nous avons pensé à un mauvais mapping des boites mails (mysql-virtual-mailbox-domains.cf, mysql-virtual-mailbox-domains.cf) cependant nous n'avons rien remarqué d'anormal
      - Nous avons remarqué qu'une erreur non fatale survient lors du make build: debconf: (TERM is not set, so the dialog frontend is not usable.) cette erreur concernerait dovecot  


