#  Besoins techniques

Le client aura besoin d'un plan d'adressage IP

Des ip fixe seront utiliser pr implémenter l adressage
les postes bénéficie -> accès service interne/externe

Faire des requête DNS au resolveur DNS 
Utilisation de l'outil dig

Chaque client doit avoir en ca possetion une liste des seurveurs de noms racines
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
- [ ] résolveur
- [ ] ressource records
- [ ] fichier de zones