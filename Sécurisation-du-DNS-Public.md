# Risque "plus precis pour le dns"
- attaque venant de l'extérieur du résea
cache poisenng enpoisonner ke cache
- attaque venant de l'intérieur du réseau
- footprinting (qui récupère nom de domaine, nom d'ordinateur DNS et les adresse IP)
- attaque par déni de service (suppression d'un service en l'inondant de requêtes)
- modification de donnée (créé adresse IP valide grâce au footprinting)
- redirection (rediriger requête vers un autres serveur

# contre-mesure 
- Mise en place d'un NAT "pas vraiment pour la secu"
- Mise en place de différent rôle au sein même de l'entreprise "trop generiqe"
- Empêcher le footprinting: 
> - Faire en sorte que les routeurs transmettent un minimum d'information qui pourrait être intercepter par du footprinting
> - Fermer les ports de serveur qui sont inutilisé
> - Utiliser un IDS qui est un service de détection d'intrusion
> - Utiliser soit même un footprinting pour connaitre qu'elles informations peuvent être récupérer par celui-ci
> - Ne pas lister les dossiers sur un serveur
> - enregistrer le domaine de façon anonyme 


# justification
- Un Nat permettra de limiter les plages d'adresse pouvant depuis l'extérieur envoyer des information/donnée au réseau interne 
- La mise en place de rôle spécifique permettra d'empêcher n'importe qui d'accéder à toutes les fonctionnalités
- Limiter la transmission d'information par les routeurs ferait en sorte que beaucoup moins d'information pourrais être récolter
- Fermer les ports, un port ouvert étant une brèche de sécurité car n'importe qui peut y entrer et ainsi récolter toutes les informations qu'il aurait besoin
- L'IDS va permettre de détecter toute activité anormales sur le réseau et permet de savoir si les intrusions ont été réussi ou non.
- Si on met nous-même en place un footprinting cela permettra de savoir qu'elles informations pourraient potentiellement être récupérer et ainsi limiter leur transmission et risque qu'elles soient interceptées
- Enregistrer son domaine de façon anonyme permettra d'empêcher le WHOIS, car celui permet d'obtenir des informations sur des adresse IP et des noms de domaines 
- Pour empêcher le Ddos, il faut mettre en place une architecture réseau redondante ce qui permet que si un serveur devait être attaquer l'autres pourrait prendre le relai 
- Une mise en place d'un serveur tampon peut aussi être une solution car il permettrait de filtrer et de nettoyer le trafic ce qui limitera les menaces pouvant s'attaquer au serveur 

# risque résiduel
- panne de service
- destruction physique du matériel
