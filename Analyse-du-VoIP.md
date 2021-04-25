# Besoin techniques
  Le client désire installer un moyen de communication disponible dans les bureaux mais aussi à l'extérieur. Les types d'appareils suivants doivent permettre aux employés de communiqué entre eux: PC, téléphone VoIP, Smartphone. Le service le plus adapté pour répondre aux besoins de Woodytoys est un PBX (Private Branch Exchange). Pour mettre en place se service, le client aurait également besoin d'un serveur VoIP.   

## Identifications des besoins
- Configuration d'un serveur VoIP
- Le DNS doit pouvoir rediriger les appels extérieurs entrant
- Mise en place d'un plan de numérotation
- Connexion entre les différents départements selon les demandes du client

## Plan de numérotation

| Département      | Numéro      | 
| ---------------- | ----------- | 
| Secrétariat      | 1000        | 
| Direction        | 1100        | 
| Comptabilité     | 1200        | 
| Comptabilité(1)  | 1201        | 
| Comptabilité(2)  | 1202        | 
| Atelier          | 1300        | 
| Hangar           | 1400        |
| Commercial(1)    | 1501        | 
| Commercial(2)    | 1502        | 

- **Hangar:**
  * Autorisez les appels internes
- **Secrétariat:**
  * Autorisez les appels externes
  * Rediriger les appels internes destinés au directeur sur le softphone de la secrétaire
- **Comptabilité:**
  * Autoriser les appels vers l'extérieur
  * Un numéro par poste
  * Un numéro commun au 2 postes (qui appelle les 2 téléphones)
- **Commercial:**
  * Ils peuvent joindre l'extérieur
  * Ils peuvent joindre tous les départements en interne
- **Directeur:**
  * Il peut appeler n'importe qui en interne comme en externe
  * Tout appel qui est destiné au directeur sera d'abord reçu par la secrétaire

**Mettre en place une messagerie vocale pour chaque employé**
 
# Identification et comparaison des solution possibles
## Descriptif des solutions possibles
1. Asterisk/FreePBX:  Asterisk est un logiciel open source gratuit créé en 1999. Depuis 2018, l'entreprise est devenue une division de Sangoma Technologies Corporation. Asterisk est le logiciel de communication pbx open source le plus utilisé. Il est régulièrement mis à jour et est connu pour être très sécurisé.   
2. Elastix/3CX logiciel open source créé en 2006 racheté en 2016 par 3CX. 3CX est le logiciel pbx le plus utilisé, de nombreuses grosses entreprises l'utilise tel que Pepsi, McDonalds, etc (src: www.3cx.com). 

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

## Choix et justification de la solution
Nous avons choisi Asterisk/FreePBX car il répond aux critères de Woodytoys. 
  - Il permet d'enregistrer une messagerie vocale personnalisée
  - Il est disponible en version ordinateur pour la secrétaire (softphone)
  - Il existe une application smartphone (Sangoma Connect)
  - Il permet de redirigé les appels destinés au directeur vers la secrétaire

Nous ne nous sommes pas tournés vers 3CX car le logiciel coûte cher, il est peu adaptable en fonction des besoins de Woodytoys. Les services les plus intéressants et utiles ne sont pas compris dans le prix de base ce qui rendrait le logiciel encore plus cher. De plus, seul l'entreprise 3CX fournit le support.    

## Eléments de configuration
- [ ] Configurer les postes téléphoniques fixes des ouvriers
   - [ ] Autorisez les appels internes
- [ ] Configurer le softphone de la secrétaire
   - [ ] Autorisez les appels externes
   - [ ] Rediriger les appels internes destinés au directeur sur le softphone de la secrétaire
- [ ] Configurer les 2 postes téléphoniques des comptables
   - [ ] Autoriser les appels vers l'extérieur 
   - [ ] Un numéro par poste
   - [ ] Un numéro commun au 2 postes (qui appelle les 2 téléphones)
- [ ] Configurer les smartphones des commerciaux
   - [ ] Ils peuvent joindre l'extérieur
   - [ ] Ils peuvent joindre tous les départements en interne
- [ ] Configurer le poste téléphonique du directeur
   - [ ] Il peut appeler n'importe qui en interne comme en externe
   - [ ] Tout appel qui est destiné au directeur sera d'abord reçu par la secrétaire
- [ ] Mettre en place une messagerie vocale pour chaque employé