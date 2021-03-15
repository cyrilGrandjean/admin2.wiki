# Besoin techniques
  Le client désire un configuration VoIP. 

  La secrétaire doit être joignable par tout le monde en interne et en externe. Elle ne dispose pas d'un poste de téléphone physique mais bien d'un softphone. Son adresse de contact est "contact@woodytoys.be".

  Les ouvriers disposent de 2 postes téléphonique un dans le hangar et l'autre dans l'atelier de production. Ils peuvent joindre n'importe quel département en interne.

  Les comptables disposent d'un poste téléphonique par bureau (2). Ils peuvent joindre tous les départements interne sauf le directeur, ils peuvent aussi joindre l'extérieur. Chaque poste possède 2 numéros un numéro spécifique au bureau et un autre qui fera sonner les 2 téléphones.

  Les commerciaux disposent de smartphones, ils peuvent joindre l'extérieur et tous les départements en interne sauf le directeur.

  Le directeur dispose d'un poste téléphonique il peut joindre tous les autres postes en interne et l'extérieur. Tous les appels vers le directeur sont redirigé vers la secrétaire (sauf la secrétaire).

  Les employés doivent avoir une messagerie vocale personnalisée.  

# Identification et comparaison des solution possibles
## Descriptif des solutions possibles
L'entreprise Woodytoys à besoin d'un pbx (private branch exchange).
1. Asterisk/FreePBX logiciel open source créé en 1999 
2. Elastix/3CX logiciel open source créé en 2006 racheté en 2016 par 3CX
3. 
## Comparatif
### **Asterisk/FreePBX**
Plateforme:
Linux, FreeBSD
Fonctionnalités:
* Possibilité de laisser des messages vocaux
* Appels de groupe
* Interactive voice response (IVR), possibilité d'interagir avec l'appareil via la voix
* Transfert d'appel automatique
* Calendrier
* Appels vidéos
* Transfert d'appel
* Partage d'écran

Compatibilité:
* Téléphone VoIP => oui
* Softphone => oui 
* Smartphone => oui (via une app)

Adaptable:
FreePBX propose des modules afin de customiser le service en fonction des besoins du client. Ces modules sont cependant payants.

Popularité:
Utilisé par plus de 1 000 000 d'entreprises (PME et GE). Grâce à sa popularité la documentation.

### **Elastix/3CX**
Plateforme:
Linux
Fonctionnalités:
* Transfert d'appel
* Appels vidéos
* Appels de groupe
* Partage d'écran
* Intégration Outlook
* Possibilité de laisser des messages vocaux
* Intégration Microsoft 365
* Gestion de messages Facebook

Compatibilité:
* Téléphone VoIP => oui
* Softphone => oui 
* Smartphone => oui (via une app)

Adaptable:
3CX n'est pas bien adaptable, il existe 3 plans tarifaires avec différentes options. La première année peut être gratuite mais le nombre de fonctionnalités sont réduite de moitié. Le tarif dépend du nombre d'utilisateurs par mois. 

Popularité:
3CX est populaire auprès de nombreuses grandes entreprises comme Pepsi, Hugo Boss, Harley Davidson, Mitsubishi, Boeing.

## Choix, descriptif précis et justification de la solution
Asterisk/FreePBX
## Eléments de configuration