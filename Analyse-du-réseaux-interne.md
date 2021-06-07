# Besoin techniques

L'entreprise a besoin :

* d'un serveur résolveur (permet de faire toutes les requêtes récursives)
* d'un serveur SOA (permet d'affirmer que le serveur interrogé est bel et bien le serveur qui gère la zone demandée.)
* d'un serveur ERP
* des postes utilisateurs

# Identification et comparaison des solutions possibles

## Descriptif des solutions possibles

### Résolveur et SOA

1) Bind 9 serveur dns crée en 1980.
2) Powerdns serveur dns crée en 1999.
3) Dnsmasq serveur dns crée en 2001.

### ERP

Pour l'ERP, les solutions sont disponibles sur la
page [analyse web public](https://github.com/cyrilGrandjean/admin2/wiki/Analyse-du-Web-Public).

## Comparatif

| server DNS | Authoritative | Recursive | Secondary mode | DNSSEC | IPv6 | Software gratuit | interface |
| ---------- | ------------- | --------- | -------------- | ------ | ---- | ---------------- | --------- |
| bind | oui | oui | oui | oui | oui | oui |  command line |
| Powerdns | oui | oui | oui | oui | oui | oui |  command line |
| dnsmasq | partiel | oui | no | oui | oui | oui |  command line |

### Résolveur et SOA

#### Bind 9

##### Avantages

* Utilisé par 79% des serveur DNS.
* Sa documentation est très complète.
* BIND 9 est une réécriture complète il est donc mieux considéré sur le plan de la sécurité.
* Compatibilité avec le DNSSEC et IPv6.

##### Inconvénients

* Consomme beaucoup de mémoire.

#### Powerdns

##### Avantages

* Compatibilité avec DNSSEC.

##### Inconvénients

* Documentation moyenne.

#### Dnsmasq

##### Avantages

* Permet la mise en cache des requêtes DNS ce qui lui permet d’augmenter sa vitesse d’exécution.
* Compatibilité avec le DNSSEC et IPv6.

##### Inconvénients

* la documentation est moyenne.

## Choix, descriptif précis et justification de la solution

### Résolveur et SOA

Nous avons décidé d'utiliser Bind 9 car il est compatible avec DNSSEC pour la sécurité et compatible avec l'adressage
ipv6.

Il est un des serveurs DNS les plus réputés et les plus utilisés. Il possède une documentation très complète. De plus,
Bind9 permet de faire resolveur mais aussi SOA.

De plus Bind offre de nombreux outils permettant la gestion d'un name serveur. Sans oublier que Bind est l'un des seuls
serveurs DNS qui couvre toutes les fonctionnalités DNS de base.

### ERP

Pour l'ERP, nous allons utiliser Apache. L'hébergeur web est parfait pour l'ERP. Apache permet de traiter du PHP. Apache
est parfaitement adéquat pour la gestion du trafic sur le site de Woodytoys.

Il fournira un hébergement stable, rapide d'accès et performant. Apache peut être configuré dynamiquement selon les
besoins de Woodytoys.

Enfin, Apache est très bien sécurisé ce qui en fait aujourd'hui l'hébergeur web le plus utilisé au monde.

## Eléments de configuration

### Résolveur et SOA

* modifier les fichiers du DNS

- [ ] ajouter un fichier db.local (fichier de la zone local)
- [ ] ajouter un fichier named.conf.internal ( pour séparer l interne de l externe)
- [ ] Intégrer le fichier named.conf.internal au fichier named.conf ( ajouter un include dans le fichier named.conf)

### ERP

- [ ] ajouter les site dans le serveur web.
- [ ] ajouter un virtual hosting sur le serveur web.
- [ ] lier le site a la base de donnée.

***

###### Source:

* https://en.wikipedia.org/wiki/Comparison_of_DNS_server_software
* https://www.isc.org/bind/
* https://fr.wikipedia.org/wiki/BIND
* https://en.wikipedia.org/wiki/BIND
* https://www.deltasight.fr/resolveur-dns-prive-grace-a-bind9/
* https://en.wikipedia.org/wiki/PowerDNS
* https://fr.wikipedia.org/wiki/Dnsmasq#:~:text=Dnsmasq%20est%20un%20serveur%20léger,service%20DNS%20d%27Internet
* https://en.wikipedia.org/wiki/Dnsmasq
* https://doc.powerdns.com/recursor/
