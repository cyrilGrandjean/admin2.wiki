#  Besoins techniques
création des fichiers de zones
posséder un soa avec un fichier de configuration apellé named.conf qui est un fichier de configuration générique
qui comprendra:
* les addresse et ports que le serveur ecoutera
* un allow-recursion ce qui permet d'empècher les requète recursive de n'importe qu elle addresse
* lui indique la zone dont il est responssable
	
posséder un resolveur avec un fichier named.conf qui est un fichier de configuration générique
qui comprendra:
* un allow-recursion ce qui permet d'empècher les requète recursive de n'importe qu elle addresse
* les addresse et ports que le serveur ecoutera
* Il pourra aussi transferer des requetes qui on pointe vers des zones inconnues vers le root server

# Identification des besoins
Bind:
Bind est le service DNS le plus utilisé 70%, il est totalement open source et est donné avec la plus part des plates forme UNIX et LINUX, il prend en charge l'ipv6 et est gratuit. De plus il utilise une signatures de transaction.

pdnsd
pdnsd est un serveur proxy DNS qui va mettre en cache pour stocker les enregistrements DNS. Il est surtout adapter pour les connections du réseau sont lent, pas très fiable, indisponible ou hautement dynamique. De plus il est sous la licence de GPL qui est une licence de logiciel libre

djbdns:
Est l'un des services DNS libre le plus utilisé. De plus il possède une forte sécurisation. Il prend aussi l'ipv6 en charge.


| Serveur Web | Mode primaire | Récursivité | Mode secondaire | Cache | DNSSEC  | IPv6     | Software gratuit | Interface                                |
| ----------- | ------------- | ----------- | --------------- | ----- | ------- | -------- | ---------------- | ---------------------------------------- |
| Bind        | oui           | oui         | oui             | oui   | oui     | oui      | oui              | Ligne de commande sur internet           |
| pdnsd       | Partiel       | oui         | Partiel         | oui   | non     | oui      | oui              | Ligne de commande et pdnsd-ctl programme |
| djbdns      | oui           | oui         | oui             | oui   | Partiel | Partiel  | oui              | Ligne de commande et internet            |

primaire: contient les noms de domaines 

secondaires: utiliser en complément de l'authoritative, il sert de copie aux zones configuré

cache: ce rappel des requetes ce qui diminue utilisation bande passante

DNSSEC: permet de sécuriser le DNS

IPv6: Permet d'écouter les addresse IPv6

interface: comment le dns peut être configuré

# Élément de configuration 
- [ ] Les fichiers de zones
- [ ] le resoleur
- [ ] le SOA	
- [ ] fichier de zones