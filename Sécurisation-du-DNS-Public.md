# Risque
DNS spoofing: ou empoisonement du cache DNS qui est utiliser pour modifier les enregistrements et ainsi rediriger le trafic vers un autre site qui resemble au site de base mais qui à
un rôle plus frauduleux.
Cela permet de pouvoir récupérer les identifiants ainsi que d'autres informations sensibles
Pour être mise en place il faut un "Man in the middle" qui est un logiciel qui permet d'intercepter les communications entre un utilisateur et le serveur DNS
Ainsi que compromettre le serveur DNS: en le piratant pour renvoyer vers d'autres adresse IP  

# Contre mesure
Utiliser un DNSSEC: ce protoquole est utiliser pour sécuriser le DNS en ajoutant un cryptage au niveau de l'authentification 
Mais DNSSEC ne protège pas pour le:
* manque de confidentialité car il ne fait qu'authentifier et ne crypte pas les messages donc une écoute du trafic peu toujours être faites
* L'énumération de zones il va même faire l'inverse car il va limite aidé. NSEC est une ressource du DNSSEC elle permet de savoir si un enregistrement existe dans une zone DNS en rassemblant et en interceptant 
 
 
# Risque 
Attaque DDoS: un DDoS est une attque visant à créer une surcharge d'un dispossitif du DNS et ainsi le rendre innacessible.
Pour être mise en place:
* Spoofing: permet d'envoyer un grand nombre de requêtes vers une multitude de serveur en donnant l'addresse IP du serveur DNS ciblé en spoofée. Les serveurs qui on recu cette requête vont 
alors refléter l'attaque en répondant à la requète relativement petite par une plus grande