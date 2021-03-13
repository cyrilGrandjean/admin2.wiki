Risque
- Le standard SMTP envoie les mail de manière non crypté et sans authentification, chaque message étant donc exposer à la vue de n'importe qui
- usurpation du noms de c'est colaborateur 
- déviation des réponse
- utilisation d'un mail d'un collaborateur

contre mesure
- utiliser ssl (secure sockets layer) pr les connection SMTP 
- STARTTLS permet à un client et un serveur de négocier utiolisation de TLS pr une connection SMTP:  Chaque bout de la connexion peut choisir d'authentifier l'autre, ou bien la connexion TLS peut être utilisée uniquement dans un but de confidentialité.
avantage: n'interfaire pas avec autres client et clients 
cryptage en tls protège aussi les en-tête de messages ce qui procure une sécurité suplémentaire

- mise en place d'un controle et d'une analyse des emails
- creer une procédure d authentification des emails
