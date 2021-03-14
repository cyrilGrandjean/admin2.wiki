# Risque
- Le standard SMTP envoie les mail de manière non crypté et sans authentification, chaque message étant donc exposer à la vue de n'importe qui
- usurpation du noms de c'est colaborateur 
- déviation des réponse
- utilisation d'un mail d'un collaborateur en créen une addresse très proche de l'original

# contre mesure
- utiliser ssl/tls (secure sockets layer)
- utiliser STARTTLS 
- utiliser SPF 
- utiliser DKIM 

- mise en place d'un controle et d'une analyse des emails
- creer une procédure d authentification des emails

# Justification
Ssl car il permet de pouvoir chiffrer les mails durant les échanges et ainsi même s'il devait être intercepter il ne pourrait pas être lut

STARTTLS permet à un client et un serveur de négocier l'utilisation de ssl pour une connection SMTP:  Chaque bout de la connexion peut choisir d'authentifier l'autre, ou utiliser la connexion ssl uniquement dans un but de confidentialité.

avantage: 
- n'interfaire pas avec les autres client et serveur
- le cryptage en ssl protège aussi les en-tête de messages ce qui procure une sécurité suplémentaire

SPF permet d'empécher les envoies de mail de n'importe où dans le monde ce qui limite les envois au serveur et au addresse IP qui auront été prédéfini

DKIM offre une cryptographie grâce à une signature numérique. Cette signature ne sera connue que par le serveur et seul les mail ayant la bonne clef ne seront pas qualifier de spam

# Risque résiduel 
- Si les utilisateurs de mails ne font pas attention et clic sur des liens noms sécuriser dans des mails
- Si certain utilisateur c'est mail ce font voler leur information