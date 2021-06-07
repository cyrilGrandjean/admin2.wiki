# Analyse de sécurité
## Identification des risques
### Attaques depuis l'intérieur:
Un pirate en interne peut profiter des vulnérabilités des protocoles ARP. Ce protocole est utilisé pour résoudre des adresses IP en adresses MAC et pour rapporter les problèmes de sécurité à des administrateurs.
  - ARP spoofing: manipulation des entrées ARP en utilisant des paquets de données falsifiées. Le but du pirate est de manipuler la table ARP de l'ordinateur client (ARP poisoning). Le pirate va pouvoir rediriger les données vers un ordinateur compromis avant de les rediriger vers l'ordinateur visé. Le pirate devient alors l'homme du milieu.
### Attaques depuis l'extérieur:
* Denial of Services (DoS): attaque consistant à surcharger un serveur afin de rendre les services indisponible aux utilisateurs légitimes.
* Distributed Denial of Service (DDoS): attaque d'un grand nombre d'adresses IP différentes afin de surcharger un serveur et de le rendre inutilisable.
* DNS cache poisoning: un pirate créé une réponse malicieuse à une requête DNS qui pointe vers un site malicieux dans le but de voler les identifiants de l'utilisateur. Le danger de cette attaque est que la réponse malicieuse du pirate peut être enregistrée dans le serveur DNS et propagée comme du poison à travers d'autres serveurs DNS car les serveurs communiquent entres eux.
* Cross Site Scripting (XSS): est une attaque qui consiste à insérer du code dans les inputs des sites web afin de le faire exécuter par des utilisateurs sans qu'ils s'en aperçoivent. Cette attaque est facilement résolvable, cependant elle doit être résolue dans le code du site web en question.   
# Contre-mesures mises en place
## Contres mesures pour les attaques internes:
  - Avoir des employés digne de confiance 
  - Surveiller le réseau interne avec des outils tels que Arpwatch. Il enregistre en continu toutes les activités ARP dans une base de données. Si il détecte une anomalie le programme enverra un mail d'avertissement à l'administrateur. Ce programme ne fonctionne qu'avec un réseau interne configuré avec des IP statiques (ce qui est le cas de Woodytoys).
  - S'assurer que le réseau interne tourne sur le protocole https ainsi toutes les informations sont encryptées.
## Contres mesures pour les attaques externes:
### DoS/DDoS 
* Installer un fail2ban fonctionnera très bien dans le cas d'une attaque DoS pourrait fonctionner moins bien contre une attaque DDoS dépendant de l'ampleur de celle-ci. (Mis en place dans la [sécurisation du prototype](https://github.com/cyrilGrandjean/admin2/wiki/S%C3%A9curisation-du-Prototype)) 
* Ne permettre que les sous-réseaux connus de l'entreprise à effectuer des requêtes, ainsi toutes requêtes d'une IP inconnue sera abandonnée.
### Attaques DNS
* Installer DNSSEC, il permet de signer la zone DNS afin de garantir son authenticité. Il permet d'éviter le man-in-the-middle car le canal est encrypté de bout en bout. Le client peut vérifier l'authenticité de la réponse DNS en la comparant avec la clé du serveur.
## Mise en place
### Refus des requêtes provenant de l'extérieur
Ne permettre que les requêtes venant de réseaux et de sous réseaux appartenant à WoodyToys. Changer le fichier named.conf.options et rajouter la commande `allow-query {};` dans les crochets rajouter tout les sous-réseaux de Woodytoys.
### HTTPS
Puisque le nom de domaine n'est pas résolvable depuis l'extérieur il n'est pas possible d'utiliser un Certificate Authority (CA) tel que Let's Encrypt. Il va falloir créer un certificat auto-signé.
Pour se faire nous avons utilisé l'outil "omgwtfssl" qui permet de créer des certificats auto-signés. Nous avons créer plusieurs certificats:
* apache.crt & apache.key: ils correspondent aux clés créer pour le serveur web (apache) afin que ce dernier puisse utiliser https. 
* ca.crt: il correspond aux clés utilisateurs afin que chaque utilisateur puisse s'identifier au sein du réseau interne.
* Avant de lancer le docker compose Dans le dossier admin2, si les clés ne sont pas créer nous avons prévu une commande dans le fichier Makefile
`make setup-ssl-apache` : va générer les certificats dans le fichier certificats. Cette commande lance un docker run du container "omgwtfssl"
* Pour tester, rentrer dans un poste utilisateur dans ce cas ci le directeur
`docker exec -ti directeur bash`
* mise à jour des certificats
`update-ca-certificates`
* test du site
`curl https://www.local`

 



 