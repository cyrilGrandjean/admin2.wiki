# Besoin technique
Il demande que c'est client puisse avoir à accès au site web de présentation de produits(www.woodytoys.be) et que les revendeur puisse accéder au site de revente (b2b.woodytoys.be)


# Identification des besoins
Mise en place d'un vps qui contiendra une image docker DNS
Plusieurs service peuvent être utiliser pour ce faire comme par exemple:
- Bind
- Dnsmasq
- djbdns
- ...

Bind:
Bind est le service dns le plus utilisé, il est totalement open source et est donné avec la plus part des plate forme UNIX et LINUX, il prend en charge l'ipv6 et est gratuit. De plus il utilise une SIGnatures de transaction

Dnsmasq:
Dnsmasq est léger et facile à configurer. Il est fait pour de petite infrastructure, il répond au requète grace à un petit cache local ou en les transmettant à un veritable serveur dns. Il prend en charge l'ipv6.

djbdns:
Est l'un des service dns libre le plus utilisé. De plus il possède une forte sécurisation. Il prend aussi l'ipv6 en charge

# choix
Nous avons décider de nous tourner vers le logiciel Bind qui est le logiciel le plus utilisé, de plus il est très flexible et complet. De plus Bind est open source ce qui veut dire que si nous le désirons nous pouvons y ajouter des fonctionnalité.
Comme il est très largement utilisé, il y a une grande communauté sur les réseau ce qui veut dire qu'il est beaucoup plus facile et rapide de trouver de l'aide ou des information concernant la configuration

# élément à configurer
- [ ] Faire un plan d'adressage IP
- [ ] Un conteneur docker qui aura l'image de bind
- [ ] Faire un fichier de zones