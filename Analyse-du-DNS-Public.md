# Besoin technique
Le client demande que chaqu'un de c'est employer puisse avoir un accès à leur mail et cela où qu'il soit. Il demande aussi que c'est client puisse avoir à accès au site web de présentation de produits(www.woodytoys.be) et que les revendeur puisse accéder au site de revente (b2b.woodytoys.be)


# Identification des besoins
Pour mettre en place cela une possibilité serait d'utiliser un vps qui contiendra une image docker DNS
Plusieurs logiciel peuvent être utiliser pour ce faire comme par exemple:
- AnserX
- Bind
- Registraire de réseau Cisco
- ...

Bind:
Bind est le logiciel dns le plus utilisé, il est totalement libre et est donné avec la plus part des plate forme UNIX et LINUX

Dnsmasq:
Dnsmasq est léger et facile à configurer. Il est fait pour de petite infrastructure, il répond au requète grace à un petit cache local ou en les transmettant à un veritable serveur dns

djbdns:
Est l'un des logiciel dns libre le plus utilisé. De plus il possède une forte sécurisation.

# choix
Nous avons décider de nous tourner vers le logiciel Bind qui est le logiciel le plus utilisé, de plus il est très flexible et complet. De plus Bind est open source ce qui veut dire que si nous le désirons nous pouvons y ajouter des fonctionnalité.
Comme il est très largement utilisé, il y a une grande communauté sur les réseau ce qui veut dire qu'il est beaucoup plus facile et rapide de trouver de l'aide ou des information concernant la configuration

# élément à configurer
- [ ] Faire un plan d'adressage IP
- [ ] Un conteneur docker qui aura l'image de bind
- [ ] Faire un fichier de zones