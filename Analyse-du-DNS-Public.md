#  Besoins techniques

Le client aura besoin d'un plan d'adressage IP
Des ip fixe seront utiliser pr implémenter l adressage
les postes bénéficie -> accès service interne/externe
pas utiliser service resolu nom, ni fourni externe 
controle trafic des employer

Faire des requête DNS au resolveur DNS 
Chaque client doit avoir en ca possetion une liste des seurveurs de noms racines
Pouvoir fairea des questions et des réponses DNS

# Solution possible
Utilisation de l'outil dig
possetion de la liste:
> garder une liste à jour (pas très performant)
> Utiliser un resolveur DNS
Les questions et reponse DNS sont appelé ressource records 

# justification solution

le resolveur DNS Va s'occuper d'éxécuter les requètes DNS à la place des hotes en maintenant la liste des serveur de noms racines à jour et pour que cela soit plus rapide une possibilité de mise en cache peut être envisagé ce qui diminuerait le nombre de requètes devant être faite
Utilisation des ressource records car il possède le nom et l'hote ou du domaine qui est concerné par un requête, ainsi que le types de ressource records devant être fait et le champs qui va permettre au serveur de nom de pouvoir encoder les information demandé

# Élément de configuration 
- [ ] Faire le plan d'adressage IP
- [ ] 
- [ ] 
- [ ]