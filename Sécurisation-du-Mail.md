# Risque
* Le standard SMTP envoie les mails de manière non crypté et sans authentification, chaque message étant donc exposer à la vue de n'importe qui, tout le monde peut les intercepter et ainsi voir leur contenu.

# Contre mesure
* Utiliser ssl/tls (secure sockets layer) car il permet de pouvoir chiffrer les mails durant les échanges et ainsi même s'il devait être intercepter il ne pourrait pas être lut
	Cela Postfix et Dovecot le font parfetement mais pour que cela soit utilisable il faut avoir un certificats qui doit valide.

# Risque 
* le SPAM, qui est un mail qui n'est pas voulu par l'utilisateur qui le recoit, c'est mail peuvent être de type publicitaire mais peuvent tout autant avoir un role plus malhonete.

# Contre mesure
Utiliser SpamAssassin qui est un lociel Open Source et qui permet d'avoir un filtre qui permet d'empécher les mails qui serait non solicité. 

* STARTTLS  qui est une extension pour le protocole TLS et qui permet le cryptage d'information, il est un protocole compatible avec de nombreux domaines et certificats.

# Risque
* Une possibilité est que des personnes non authoriser accède au serveur mail

# Contre mesure
Mettre en place un fail2ban pour pouvoir empêcher les ip suspecte d'accéder à notre serveur en bloquant celle qui tenterait de ce connecté en fesant un brute force 

# Risque résiduel 
- Si les utilisateurs de mails ne font pas attention et clic sur des liens noms sécuriser dans des mails
- Si certain utilisateur c'est mail se font voler leur information
