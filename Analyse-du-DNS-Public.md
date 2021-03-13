#  Besoins techniques

Le client aura besoin d'un plan d'adressage IP

posséder un fichier de configuration apellé resolv.conf
car sans cela le resolveur ne pourrait pas être utiliser 

posséder un fichier named.conf car celui-ci permet de gérer les tables de noms et doit être lancé pendant la procédure d'initialisation du système d'exploitation

Faire des requête DNS au resolveur DNS 
Utilisation de l'outil dig car cette commande permet d'interoger le serveurs DNS et de diagnostiquer s'il y a un problème dans la résolution de nom

Chaque client doit avoir en ca possetion une liste des serveurs de noms racines
solution:
> garder une liste à jour (pas très performant)

> Utiliser un resolveur DNS

le resolveur DNS Va s'occuper d'éxécuter les requètes DNS à la place des hotes en maintenant la liste des serveur de noms racines à jour et pour que cela soit plus rapide une possibilité de mise en cache peut être envisagé ce qui diminuerait le nombre de requètes devant être faite

Pouvoir faire des questions et des réponses DNS
Les questions et reponse DNS sont appelé ressource records 
Utilisation des ressource records car il possède le nom et l'hote ou du domaine qui est concerné par un requête, ainsi que le types de ressource records devant être fait (A, SOA, NS, ...) et le champs qui va permettre au serveur de nom de pouvoir encoder les information demandé

posséder un dossier reprenant tout les noms de domaines, domaines associer, ...
c est dossier sont appellé fichier de zones 
Ils sont utiliser car il regroupe beaucoup d'information:
- Nom de domaines et domaines secondaires associer
- addresse ip
- serveur mail
- enregistre aussi le ressource records



# Élément de configuration 
- [ ] Faire le plan d'adressage IP
- [ ] resolv.conf
- [ ] named.conf
- [ ] résolveur
- [ ] ressource records
- [ ] fichier de zones