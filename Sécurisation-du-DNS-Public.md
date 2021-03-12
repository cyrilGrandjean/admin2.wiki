# Risque
- attaque venant de l'extérieur du réseau
- attaque venant de l'intérieur du réseau
- footprinting (qui récupère nom de domaine, nom d'ordi DNS et les address IP)
- attaque par déni de service (suppréssion d'un service en linondnat de requete)
- modif de donnée (créé add IP valide grace au foodprinting
- redirection (rediriger requete vers un autres serveur

# contre-mesure 
- Mise en place d'un NAT
- Mise en place de différent role au sein même de l'entreprise
- Empécher le footprinting: 
      - Faire en sorte que les routeur transmette un minimum d'information qui pourrait être intercepter par du footprinting
      - Fermer les ports de serveur qui sont inutiles
      - Utiliser un IDS qui est un service de detection d'intrusion
      - Utiliser soit même un footprinting pour connaitre qu'elle information peuvent être recuperer par celui-ci
      - Ne pas lister les dossier sur un serveur


# justification
- Un Nat permettra de limiter les plages d'addresse pouvant depuis l'exterieur envoyer des choses au reseau intrne 
- La mise en place de rôle spécifique permettra d'empécher n'importe qui d'accéder à toute les fonctionnalité
- Limiter la transmission d'information par les routeurs fera en sorte que beaucoup moins d'information pourrais être récolter
- Fermer les ports car un port ouvert est une brèche de sécurité car n'importe qui peut y entré et ainsi récolter toute les informations qu'il aurait besoin