# Risque
* Le standard SMTP envoie les mails de manière non crypté et sans authentification, chaque message étant donc exposer à la vue de n'importe qui, tout le monde peut les intercepter et ainsi voir leur contenu.

# Contre mesure
* Utiliser ssl/tls (secure sockets layer) car il permet de pouvoir chiffrer les mails durant les échanges et ainsi même s'il devait être intercepter il ne pourrait pas être lut
	Cela Postfix et Dovecot le font parfaitement mais pour que cela soit utilisable il faut avoir un certificat qui soit valider.

# Risque 
* le SPAM, qui est un mail qui n'est pas voulu par l'utilisateur qui le reçoit, c'est mail peuvent être de type publicitaire mais peuvent tout autant avoir un rôle plus malhonnête.

# Contre mesure
Utiliser SpamAssassin qui est un logiciel Open Source et qui permet d'avoir un filtre qui permet d'empêcher les mails qui serait non sollicité. 

* STARTTLS qui est une extension pour le protocole TLS et qui permet le cryptage d'information, il est un protocole compatible avec de nombreux domaines et certificats.

# Risque
* Une possibilité est que des personnes non autoriser accède au serveur mail

# Contre mesure
Mettre en place un fail2ban pour pouvoir empêcher les ips suspecte d'accéder à notre serveur en bloquant celle qui tenterait de ce connecté en fessant un brute force 

# Risque 
* Spoofing: utilisation d'un mail d'un collaborateur en créent une adresse très proche de l'original

# Contre mesure
Utiliser SPF qui permet d'empêcher les envois de mail de n'importe où dans le monde ce qui limite les envois au serveur et aux adresses IP qui auront été prédéfini

# Contre-mesures mises en place
Chiffrer les mail grâce à ssl/tls pour que les mails ne puissent pas être lu durant les échanges

Déployé SPF/DKIM/DMARK

Mise en place d'un fail2ban pour permettre de filtrer les mails qui serait indésirable (SPAM)

Déploiement d'un fail2ban pour pouvoir empêcher les ips qui seraient suspecte

# Risque résiduel 
- Si les utilisateurs de mails ne font pas attention et clic sur des liens noms sécuriser dans des mails
- Si certain utilisateur c'est mail se font voler leur information
