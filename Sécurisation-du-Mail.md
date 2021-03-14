Risque
- Le standard SMTP envoie les mail de manière non crypté et sans authentification, chaque message étant donc exposer à la vue de n'importe qui
- usurpation du noms de c'est colaborateur 
- déviation des réponse
- utilisation d'un mail d'un collaborateur en créen une addresse très proche de l'original

contre mesure
- utiliser ssl (secure sockets layer) pour les échanges de mails car celui-ci permet de chiffrer un mail
- STARTTLS permet à un client et un serveur de négocier l'utilisation de ssl pour une connection SMTP:  Chaque bout de la connexion peut choisir d'authentifier l'autre, ou bien la connexion ssl peut être utilisée uniquement dans un but de confidentialité.
avantage: n'interfaire pas avec les autres client et serveur
cryptage en ssl protège aussi les en-tête de messages ce qui procure une sécurité suplémentaire
- utiliser SPF qui permet d'empécher les envoies de mail de partout dans le monde ce qui limite les envois au serveur et au addresse IP qui auront été prédéfini
- utiliser DKIM qui offre une cryptographie grace à une signature numérique. Cette signature ne sera connue que par le serveur et seul les mail ayant la bonne clef ne seront pas qualifier de spam

- mise en place d'un controle et d'une analyse des emails
- creer une procédure d authentification des emails


