#  Besoins techniques
Pour que le DNS puisse être fonctionnelle, il nous faudra créer des fichiers de zones. Ceux-ci gèrerons les informations que le dns recevra.
De plus il nous faudra posséder un SOA avec un fichier de configuration appelé named.conf ce fichier est un fichier de configuration générique
qui comprendra, les adresse et ports que le serveur écoutera, un allow-recursion qui permet d'empêcher les requêtes récursives de n'importe qu'elle adresse et lui indique la zone dont il est responsable

https://www.it-connect.fr/chapitres/dns-installer-un-serveur-bind-sous-linux/

https://www.zytrax.com/books/dns/ch4/

# Identification des besoins
Bind:
Bind est le service DNS le plus utilisé 70%, il est totalement open source et est donné avec la plus part des plates forme UNIX et LINUX, il prend en charge l'ipv6 et est gratuit. De plus il utilise une signatures de transaction.

http://mydns.bboy.net./survey/

https://www.isc.org/bind/

pdnsd:
pdnsd est un serveur proxy DNS qui va mettre en cache pour stocker les enregistrements DNS. Il est surtout adapter pour les connections du réseau sont lent, pas très fiable, indisponible ou hautement dynamique. De plus il est sous la licence de GPL qui est une licence de logiciel libre

djbdns:
Est l'un des services DNS libre le plus utilisé. De plus il possède une forte sécurisation. Il prend aussi l'ipv6 en charge.


| Serveur Web | Mode primaire | Récursivité | Cache | DNSSEC  | IPv6     | Software gratuit | Interface                                |
| ----------- | ------------- | ----------- | ----- | ------- | -------- | ---------------- | ---------------------------------------- |
| Bind        | oui           | oui         | oui   | oui     | oui      | oui              | Ligne de commande sur internet           |
| pdnsd       | Partiel       | oui         | oui   | non     | oui      | oui              | Ligne de commande et pdnsd-ctl programme |
| djbdns      | oui           | oui         | oui   | Partiel | Partiel  | oui              | Ligne de commande et internet            |

https://en.wikipedia.org/wiki/Comparison_of_DNS_server_software

primaire: contient les noms de domaines 

cache: ce rappel des requêtes ce qui diminue utilisation bande passante

DNSSEC: permet de sécuriser le DNS

IPv6: Permet d'écouter les adresse IPv6

interface: comment le DNS peut être configuré

# Choix
Nous avons décidé d'utiliser bind car celui-ci est open source.

Nous voulions un DNS qui ait une bonne documentation de configuration et une communauté active, ce qui permettrait de trouver rapidement des réponses à des problèmes que nous pourrions rencontrer. Ce à quoi Bind répond parfaitement.
Cela pars le faite qu'il est le logiciel DNS le plus utilisé dans le monde, il possède donc une grande communauté et beaucoup de documentation sur internet.

Ils nous fallait aussi un DNS qui soit stable et qui prenne en charge l'IPv6 ce que bind fait parfaitement.

De plus il nous fallait un DNS qui puisse définir un ou plusieurs fichiers de zones pour le qu'elle ce DNS pourrait faire autorité et cette notion est intégré à bind depuis BIND8.

Il fallait aussi que ce DNS soit sécuriser et Bind prend complétement en charge DNSSEC depuis Bind9 qui est une spécification de l'IETF. Cela va par exemple, permettre de fournir au client DNS un cryptage au niveau de l'authentification.

Enfin Bind est un DNS à part entière et ne sert pas d'intermédiaire.

https://www.isc.org/dnssec/

# Élément de configuration 
- [ ] faire le fichier de configuration
- [ ] Les fichiers de zones
- [ ] le SOA
