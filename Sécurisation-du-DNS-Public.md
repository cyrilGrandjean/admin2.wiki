# Risque 
Interception des paquets: 

DNS spoofing: ou empoisonnement du cache DNS est utilisé pour modifier les enregistrements et ainsi rediriger le trafic vers un autre site qui ressemble au site de base, mais avec un rôle frauduleux.

Cela permet de pouvoir par exemple de récupérer les identifiants ainsi que d'autres informations sensibles.

Pour être mise en place il faut un "Man in the middle" qui est un logiciel qui permet d'intercepter les communications entre un utilisateur et le serveur DNS

	
# Contre mesure
DNSSec: ce protocole est utiliser pour sécuriser le DNS en ajoutant un cryptage au niveau de l'authentification.

Mais DNSSEC ne protège pas pour:

* Le manque de confidentialité car il ne fait qu'authentifier et ne crypte pas les messages donc une écoute du trafic peut toujours être faites.
* L'énumération de zones il va même faire l'inverse car il va limite aider. NSEC est une ressource du DNSSEC qui permet de savoir si un enregistrement existe dans une zone DNS en les ressemblants.
    
	
# Risque 
Attaque par déni de service: exemple le DDoS qui est une attaque visant à créer une surcharge d'un dispositif du DNS et ainsi le rendre inaccessible.

Pour être mise en place:
* Spoofing: permet d'envoyer un grand nombre de requêtes vers une multitude de serveur en donnant l'adresse IP du serveur DNS ciblé en spoofée. Les serveurs qui ont reçu cette requête vont alors refléter l'attaque en répondant à la requête relativement petite par une plus grande.

Cette attaque ne permet pas à proprement dis de récupérer des informations mes permet de pouvoir empêcher l'accès à certain service ou au moins les inhibés.

# Contre mesure
Redondance: En mettant en place de la redondance, cela permettra de faire en sorte que si le service venait à tomber, il pourrait être remplacer par celui fessant la redondance le temps de le réparer ou de stopper l'attaque.

Serveur tampon: ou "cleaning center", ce serveur tampon ferait en sorte de pouvoir filtrer le trafic et ne laisser entrer que ce qui est autoriser.

Architecture: Mettre en place une architecture ou les différents services ne serait pas regrouper tous ensemble permettrait que si un service ce fait attaquer les autres n'en souffriront pas.

# Risque
Transfert de Zone: Il faut empêcher qu'un autres serveur DNS puisse répondre au requête et ainsi rediriger l'utilisateur vers un site qui serait frauduleux.

# Contre mesure
Mettre allow-transfer { none;};
