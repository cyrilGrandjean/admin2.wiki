# Besoin technique "besoin précis SOA,... pas le cdc besoin technicien"
Il demande que ces clients puissent avoir accès au site web de présentation de produits(www.woodytoys.be) et que les revendeurs puissent accéder au site de revente (b2b.woodytoys.be)

"pas parler de docker"
# Identification des besoins
Mise en place d'un VPS qui contiendra une image docker DNS
Plusieurs services peuvent être utilisé pour ce faire comme par exemple:
- Bind
- Dnsmasq
- djbdns
- ...

Bind:
Bind est le service DNS le plus utilisé, il est totalement open source et est donné avec la plus part des plates forme UNIX et LINUX, il prend en charge l'ipv6 et est gratuit. De plus il utilise une signatures de transaction.

Dnsmasq:
Dnsmasq est léger et facile à configurer. Il est fait pour de petite infrastructure, il répond aux requêtes grâce à un petit cache local ou en les transmettant à un véritable serveur DNS. Il prend en charge l'ipv6.
"sers d'intermediaire"

djbdns:
Est l'un des services DNS libre le plus utilisé. De plus il possède une forte sécurisation. Il prend aussi l'ipv6 en charge.

# Choix "trop leger"
Nous avons décider de nous tourner vers le service Bind qui est le service le plus utilisé, de plus il est très flexible et complet. De plus Bind est open source ce qui veut dire que si nous le désirons nous pouvons y ajouter des fonctionnalités.
Comme il est très largement utilisé, il y a une grande communauté sur les réseaux ce qui veut dire qu'il est beaucoup plus facile et rapide de trouver de l'aide ou des informations concernant la configuration

# élément à configurer
- [ ] Faire un plan d'adressage IP "pas pr le dns"
- [ ] Un conteneur docker qui aura l'image de Bind
- [ ] Faire un fichier de zones
