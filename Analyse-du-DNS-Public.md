#  Besoins techniques
Pour que le DNS puisse être fonctionnel, il nous faudra un serveur SOA.

Pour pouvoir fournir un nom de domaine accessible depuis internet (www.woodytoys.be)

https://www.it-connect.fr/chapitres/dns-installer-un-serveur-bind-sous-linux/

https://www.zytrax.com/books/dns/ch4/

# Identification des besoins
BIND:
BIND est le service DNS le plus utilisé 70%, il est totalement open source et est donné avec la plupart des plates forme UNIX et LINUX, il prend en charge l'ipv6 et est gratuit. De plus il utilise une signature de transaction.

http://mydns.bboy.net./survey/

https://www.isc.org/bind/

pdnsd:
pdnsd est un serveur proxy DNS qui va mettre en cache pour stocker les enregistrements DNS. Il est surtout adapté pour les connections du réseau sont lent, pas très fiable, indisponible ou hautement dynamique. De plus il est sous la licence de GPL qui est une licence de logiciel libre

djbdns:
Est l'un des services DNS libre le plus utilisé. De plus il possède une forte sécurisation. Il prend aussi l'ipv6 en charge.


| Serveur Web | Mode autoritaire | Récursivité | Cache | DNSSEC  | IPv6     | Software gratuit | Interface                                |
| ----------- | ------------- | ----------- | ----- | ------- | -------- | ---------------- | ---------------------------------------- |
| BIND  | oui           | oui         | oui   | oui     | oui      | oui              | Ligne de commande sur internet           |
| pdnsd       | capacité limitée       | oui         | oui   | non     | oui      | oui              | Ligne de commande et pdnsd-ctl programme |
| djbdns      | oui           | oui         | oui   | pas entièrement pris en charge | pas entièrement pris en charge  | oui              | Ligne de commande et internet            |

https://en.wikipedia.org/wiki/Comparison_of_DNS_server_software
https://fr.qaz.wiki/wiki/Comparison_of_DNS_server_software#pdnsd

autoritaire: contient les noms de domaines 

cache: ce rappel des requêtes ce qui diminue utilisation bande passante

DNSSEC: permet de sécuriser le DNS

IPv6: Permet d'écouter les adresse IPv6

interface: comment le DNS peut être configuré

# Choix
Nous avons décidé d'utiliser BIND car celui-ci est open source.

Nous voulions un DNS qui ait une bonne documentation de configuration et une communauté active, ce qui permettrait de trouver rapidement des réponses à des problèmes que nous pourrions rencontrer. Ce à quoi BIND répond parfaitement.
Cela part la faite qu'il est le logiciel DNS le plus utilisé dans le monde, il possède donc une grande communauté et beaucoup de documentation sur internet.

Il nous fallait aussi un DNS qui soit stable et qui prenne en charge l'IPv6 ce que BIND fait parfaitement.

De plus il nous fallait un DNS qui puisse définir un ou plusieurs fichiers de zones pour le qu'elle ce DNS pourrait faire autorité et cette notion est intégré à BIND depuis BIND8.

Il fallait aussi que ce DNS soit sécurisé et BIND prend complétement en charge DNSSEC depuis Bind9 qui est une spécification de l'IETF. Cela va par exemple, permettre de fournir au client DNS un cryptage au niveau de l'authentification.

Enfin BIND est un DNS à part entière et ne sert pas d'intermédiaire.

https://www.isc.org/dnssec/

# Élément de configuration 

- [ ] un SOA:
 - qui fera autorité sur la zone l2-4.ephec-ti.be avec un record MX pour le mail.l2-4.ephec-ti.be
 - qui n'autorise pas la récursion

