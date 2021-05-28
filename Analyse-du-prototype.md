# VPS
Pour mettre en place les différents services, nous avons décidé de tout mettre sur un seul vps, celui de Cyril Grandjean.

D'une part cela permet d'avoir une meilleure sécurité car nous n’avons pas besoin de firewall entre les différents vps.

D'autres part tout est regroupé en un seul point donc il est plus facile de faire le maintien du serveur.

Cela permet aussi de faire des économies car nous n'avons besoin que d'un seul vps.

Finalement cela permet de pouvoir lancer et paramétrer les différents services en une seul fois.

# Docker
Chaque service que nous utiliserons auront leurs propres centenaire docker dédié excepté pour le DNS externe et le DNS externe qui seront rassembler dans le même conteneur.

# Subnet

### Trusted zone 
192.168.10.0/24
* BDD: 192.168.10.2

### DMZ
192.168.30.0/24
* DNS: 192.168.30.2
* WEB: 192.168.30.3
* VOIP: 192.168.30.4
* Mail: 192.168.30.5

### Zone Entreprise
192.168.0.0/24
* Directeur: 192.168.0.2
* Commerciaux 1: 192.168.0.34
* Commerciaux 2: 192.168.0.35
* Secrétaire: 192.168.0.66
* Hangar: 192.168.0.99
* Atelier: 192.168.0.98
* Comptable 1: 192.168.0.130
* Comptable 2: 192.168.0.131

# limitation au niveau du prototype
Le problème de notre prototype est qu'il est simulé, donc si nous voulons le configuré pour une entreprise réelle nous devons faire en sorte qu'il soit le plus semblable possible à ce que nous aurions dû faire dans le monde réel.

En d’autres mots, nous allons devoir faire en sorte que les services soit le plus indépendant possible pour qu'on puisse les implémentés facilement dans le réseau réel.
De plus, tout ce que nous simulons comme par exemple les postes de travail, vont devoir être enlevé et remplacé par des postes réels.

![shema vps](https://github.com/cyrilGrandjean/admin2/blob/WIKI/vps.PNG)

![shema reseaux](https://github.com/cyrilGrandjean/admin2/blob/WIKI/schema.png)
**Trusted Zone:**
<br>
La zone de confiance est une zone dans laquelle le firewall autorise un certain trafic en général pour la récolte de données. Elle n'est pas accessible depuis le réseau externe.
<br>
Dans notre cas, Nous y avons placé la base de données de Woody Toys.
 
**Demilitarized Zone (DMZ):**
<br>
La zone démilitarisée est un sous réseau séparé et isolé du réseau local par un pare-feu. Ce sous-réseau contient des serveurs qui sont susceptibles d'être accédé par internet. Par soucis de sécurité, la DMZ est isolée du réseau local ainsi le pare-feu bloquera toute requête entrante en direction du réseau local. En cas de faille, le pirate n'aura pas accès aux données du réseau local juste aux machines de la DMZ.
<br>
Dans notre cas la DMZ contient,
  * Le serveur WEB, il contient 2 sites web différents qui doivent tous les deux être accessible depuis internet.
  * Le serveur Mail, il doit être capable d'envoyer des mails aussi bien en interne qu'en externe il est donc indispensable qu'il ait accès à internet.
  * Le serveur VoIP, la secrétaire ainsi que les commerciaux doivent être joignable depuis l'extérieur.
  * Le DNS

**Choix architecture réseau:**
<br>
Nous avons choisi de regrouper les services qui forment le DNS ensemble (SOA interne et externe, résolveur). Bind nous permet de rassembler et de différencier les différents services du serveur grâce au view externe pour le DNS externe et au view interne pour le DNS interne. 
Cette configuration permet une seule sécurisation. Cette architecture est aussi plus simple à mettre en place et à modifier. L'inconvénient d'une telle configuration est qu'elle expose plus le DNS interne.
<br>
Ensuite, Nous avons décidé de rassembler tous les sites sur le même serveur web. Les sites utilisent les mêmes configurations, grâce à cela, nous avons pu faire virtual hosting afin de séparer les sites au sein du serveur web. Cette architecture nous permet de sécuriser le serveur web de manière plus simple. Cependant, une telle configuration expose plus les sites internes. 


**Zone Entreprise (LAN):**
<br>
Le Local Area Network contient tous les ordinateurs des employés de Woody Toys ainsi que les téléphones VoIP.

