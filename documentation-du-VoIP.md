# Organisation de la configuration du VOIP

Les fichiers de configuration du voip se trouve ici:
"mettre la branche" 
Ils sont organisés comme suit:
* conf
	* extensions.conf
	* features.conf
	* rtp.conf
	* sip.conf
	* users.conf
	* voicemail.conf
* Dockerfile

Le Dockerfile va permettre de pouvoir installer asterisk sur debian et faire une copie de la configuration à la bonne place

## sip.conf
Contient la configuration de base d'Asterisk

## users.conf
Contient la configuration pour les utilisateurs

## extenssion.conf
Permet de pouvoir lier les appels ensemble

## voicemail.conf
Permet de pouvoir gérer les boites mails

# Maintenance
## Mettre à jour Asterisk
* ouvrir le terminal
* taper la commande "sudo apt update" pour récupérer l'index du package
* taper la commande sudo apt install asterisk
* si asterisk avait déjà été installé, il essayera de se mettre à jour vers la dernière version. Si vous ne voulez pas 
Les nouveaux packages. La commandes "apt --only-upgrade install asterisk" ne mettra à jour que les packages qui étaient déjà installés

## Ajout d’un nouvel utilisateur
Pour l'ajout d'un utilisateur il faut:
* ajouter un utilisateur dans user.conf
```
["numéro de téléphone"](base, "catégorie du numéro de téléphone")
fullname="nom complet de l'utilisateur"
secret="mot de passe de l'utilisateur"
```
* ajouter de l'utilisateur dans voicemail.conf
dans la catégorie correspondante à l'utilisateur,
```
[la catégorie de l'utilisateur]
"numéro de téléphone" => "le mot de passe de la boite mail", "le nom de la parsonne possédant la boite mail"
```


Pour ce qui est du fichier "enxtension.conf", celui-ci est variable et n'est pas hard coder, donc il n'y a pas de modification manuel à y apporter car elles se feront automatiquement faite.

## Retirer un utilisateur
Pour retirer un utilisateur il faut:
* dans le fichier user.conf:
Retirer les informations de l'utilisateur
```
["numéro de téléphone"](base, "catégorie du numéro de téléphone")
fullname="nom complet de l'utilisateur"
secret="mot de passe de l'utilisateur"
```

* dans le fichier voicemail.conf
Retirer la ligne de l'utilisateur, 
```
[la catégorie de l'utilisateur]
"numéro de téléphone" => "le mot de passe de la boite mail", "le nom de la personne possédant la boite mail"
```

# Troubleshooting
Si le voip venait à être dysfonctionnel:
* Aller voir les logs: /var/log/asterisk/message

Erreurs fréquentes
* retransmission timeout: le paquet met trop de temps pour être envoyé ce qui stoppe la connexion -> erreur 408
     * une possibilité pour réparer cela serait de faire un redémarrage du softphone et vérifier l'enregistrement

* erreur Gone: indique que l'utilisateur qu'on tente de joindre a déjà existé sur le serveur mais actuellement il n'existe plus -> erreur 410
     * Pour réparer cela, il faut contacter l'administrateur, pour qu'il indique la manière de joindre l'utilisateur ou qu'il ajoute l'utilisateur

* erreur Unsupported Media Type: cette erreur indique que le serveur ne peut pas traiter une demande car le contenu du message n'est pas supporté par le serveur -> erreur 415
     *  Pour réparer cela, il faut que l'utilisateur utilise un contenu supporté par le serveur ou que l'administrateur du réseau modifie le serveur pour qu'il puisse autoriser plus de format de message  
 
