# Analyse de sécurité
## Identification des risques
### Attaques depuis l'intérieur:
Un pirate en interne peut profiter des vulnérabilités des protocoles ARP. Ce protocole est utilisé pour résoudre des adresses IP en adresses MAC et pour rapporter les problèmes de sécurité à des administrateurs.
  - ARP spoofing: manipulation des entrées ARP en utilisant des paquets de données falsifiées. Le but du pirate est de manipuler la table ARP de l'ordinateur client (ARP poisoning). Le pirate va pouvoir rediriger les données vers un ordinateur compromis avant de les rediriger vers l'ordinateur visé. Le pirate devient alors l'homme du milieu.
### Attaques depuis l'extérieur:
* Denial of Service (DoS): attaque d'une IP consistant à surcharger un serveur afin de rendre le service indisponible aux utilisateurs légitimes.
* Distributed Denial of Service (DDoS): attaque d'un grand nombre d'adresses IP différentes afin de surcharger un serveur et de le rendre inutilisable.
*   
# Contre-mesures mises en place
## Contres mesures pour les attaques internes:
  - Avoir des employés digne de confiance 
  - Surveiller le réseau interne avec des outils tels que Arpwatch. Il enregistre en continu toutes les activités ARP dans une base de données. Si il détecte une anomalie le programme enverra un mail d'avertissement à l'administrateur. Ce programme ne fonctionne qu'avec un réseau interne configuré avec des IP statiques (ce qui est le cas de Woodytoys).
## Contres mesures pour les attaques externes:
### DoS/DDoS 
* Installer un fail2ban fonctionnera très bien dans le cas d'une attaque DoS pourrait fonctionner moins bien contre une attaque DDoS dépendant de l'ampleur de celle-ci. (Mis en place dans la [sécurisation du prototype](https://github.com/clementinesacre/AdminReseauxII/wiki/S%C3%A9curisation-du-prototype)) 
* Ne permettre que les sous-réseaux connus de l'entreprise à effectuer des requêtes, ainsi toutes requêtes d'une IP inconnue sera abandonnée.
