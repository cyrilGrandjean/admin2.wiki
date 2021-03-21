# Besoin techniques
L'entreprise a besoin:
 * d'un service SMTP
 * d'un service IMAP/POP3


# Identification et comparaison des solution possibles
## Descriptif des solutions possibles
pour le MTA (SMTP)
 1. sendmail	Service SMTP open source crée en 1983
 2. qmail		Service SMTP open source crée en 1998
 3. postfix 	Service SMTP open source crée en 1995

pour le MDA (IMAP/POP)
 1. procmail	crée en 1990 (service MDA)
 2. dovecot		crée en 2002 (Service IMAP et POP incluant un MDA)

## Comparatif
### Pour le MTA
#### 1. Sendmail
Un MTA à usage généralement utilisé pour le routage des e-mails. Il prend en charge différents types de méthodes de transfert d'e-mails et de remise d'e-mails, dans lesquels SMTP (Simple Mail Transfer Protocol) est utilisé pour transporter des e-mails sur Internet. Certains des avantages et des inconvénients de Sendmail sont indiqués ci-dessous:

##### Avantages
* Portabilité
* Souplesse
* Facile à configurer

##### Inconvénients
* Difficile à personnaliser
* Mécanisme de sécurité inadéquat

#### 2. Qmail
un MTA pour linux et autre dérivés d'Unix. Il possède la même utilité que sendmail mais possède une architecture modulaire.
##### Avantages
* sécurité convenable
* Compatible avec sendmail
##### Inconvénients
* sa documentation est limité
#### 3. Postfix
Un MTA gratuit et open source le plus couramment utilisé pour décider des itinéraires et envoyer des e-mails. Il s'agit d'un serveur de messagerie multi-plateforme qui peut être installé sur la plupart des systèmes d'exploitation UNIX. Postfix se compose de nombreux programmes serveur et client, dans lesquels les programmes serveur s'exécutent principalement dans le backend et les programmes client sont appelés par l'administrateur système ou les programmes utilisateur.

##### Avantages
* Serveur de messagerie orienté sécurité
* Fournit une documentation détaillée
* Fonctionne bien dans les opérations de mise en file d'attente élevée
* Fournit la compatibilité Sendmail
* Développement actif
* Configuration est simple, selon les paramètres du fichier de configuration

##### Inconvénients
* Difficile à personnaliser selon les besoins des utilisateurs

### Pour le MDA
#### 1. procmail
un utilitaire de traitement des e-mails, qui peut aider à filtrer les e-mails. Il peut trier le courrier entrant en fonction de l'expéditeur, de la ligne d'objet, de la longueur du message, des mots-clés du message, etc.
#### 2. dovecot
un serveur de messagerie open source IMAP et POP3 pour les systèmes de type Linux / UNIX, écrit avec la sécurité avant tout.


## Choix, descriptif précis et justification de la solution
Pour les MTA, nous allons utiliser Postfix.  Il possède une documentation détaillée, se serveur de messagerie est orienté sécurité.  Sa configuration est simple selon les paramètres du fichier de configuration.  Il s'agit d'un serveur de messagerie multi-plateforme qui peut être installé sur la plupart des systèmes d'exploitation UNIX.

Pour les MDA, nous allons utiliser Dovecot qui permet de mettre en place le service POP3 et IMAP. Il a été développer de tels façons a favoriser la sécurité.  Il offre aux administrateurs de nombreux outils de migration des serveurs Uw-IMAP, Uw-POP3, Linuxconf, VIMAP, Courier IMAP et POP3

## Eléments de configuration
Pour MTA:

- [ ] installer Postfix
- [ ] configurer le service

Pour DMA:

- [ ] installer dovecot-imapd et dovecot-pop3d
- [ ] configurer le service.

Effectuer des tests d'envoi de mail:
- [ ] intérieur vers intérieur
- [ ] intérieur vers extérieur
- [ ] extérieur vers intérieur

***
###### Source:
* https://fr.wikipedia.org/wiki/Sendmail
* https://en.wikipedia.org/wiki/Sendmail
* https://fr.wikipedia.org/wiki/Postfix
* https://en.wikipedia.org/wiki/Postfix_(software)
* https://fr.wikipedia.org/wiki/Qmail
* https://en.wikipedia.org/wiki/Qmail
* https://fr.wikipedia.org/wiki/Dovecot
* https://fr.wikipedia.org/wiki/Procmail
* https://en.wikipedia.org/wiki/Procmail
* https://linuxhint.com/postfix_vs_sendmail/#:~:text=The%20most%20common%20difference%20between,always%20running%20at%20the%20backend.
* https://www.slant.co/versus/4996/4997/~postfix_vs_qmail
