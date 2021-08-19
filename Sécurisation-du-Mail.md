[Video securisation](https://ephec-my.sharepoint.com/:v:/g/personal/he201775_students_ephec_be/ER7iin4fiZRIi7ISFm3CuXEBYOrvdV82IAgssrV-qkwTNw?e=IEGSKN)
# Risque
* Le standard SMTP envoie les mails de manière non crypté et sans authentification, chaque message étant donc exposé à la vue de n'importe qui, tout le monde peut les intercepter et ainsi voir leur contenu.

# Contre mesure
* Utiliser ssl/tls (secure sockets layer) car il permet de pouvoir chiffrer les mails durant les échanges et ainsi même s'il devait être intercepté il ne pourrait pas être lu
	Cela Postfix et Dovecot le font parfaitement mais pour que cela soit utilisable il faut avoir un certificat qui soit validé.

# Risque 
* le SPAM, qui est un mail qui n'est pas voulu par l'utilisateur qui le reçoit, ces mails peuvent être de type publicitaire mais peuvent tout autant avoir un rôle plus malhonnête.

# Contre mesure
Utiliser SpamAssassin qui est un logiciel Open Source et qui permet d'avoir un filtre qui permet d'empêcher les mails qui seraient non sollicité. 

* STARTTLS qui est une extension pour le protocole TLS et qui permet le cryptage d'informations, il est un protocole compatible avec de nombreux domaines et certificats.

# Risque
* Une possibilité est que des personnes non autorisé accède au serveur mail

# Contre mesure
Mettre en place un fail2ban pour pouvoir empêcher les ips suspecte d'accéder à notre serveur en bloquant celle qui tenterait de se connecter en faisant un brute force 

# Risque 
* Spoofing: utilisation d'un mail d'un collaborateur en créant une adresse très proche de l'originale

# Contre mesure
Utiliser SPF qui permet d'empêcher les envois de mail de n'importe où dans le monde ce qui limite les envois au serveur et aux adresses IP qui auront été prédéfinies

# Contre-mesures mises en place
Tous d'abort pour les contres mesures qui vont être mise en place, nous aurons le chiffrements des mails grâce à ssl/tls pour que les mails ne puissent pas être lus durant les échanges

Ensuite un déployé SPF/DKIM/DMARK va être mis en place pour avoir une bonne authentification des mails 

Dernièrement mise un place d'un spamAssassin pour pouvoir bloquer les potentiel spam


# Risque résiduel 
- Si les utilisateurs de mails ne font pas attention et clic sur des liens non sécurisés dans des mails
- Si certains utilisateurs se font voler leurs informations

# Installation

# Installation SPF

Dans le fichier de zone du DNS externe ajouter le record
```
@	IN	TXT	"v=spf1 include:mail.domaine ip4:YOUR_IPv4_ADDRESS ~all"
```

Relancer Bind9 

Ensuite installer SPF avec
```
apt install postfix-policyd-spf-python
```

Pour activer le service ajouté ceci commande dans le fichier /etc/postfix/master.cf
```
policy-spf unix - nn - - spawn
      user = personne argv = /usr/bin/policyd-spf
```
Ensuite dans le fichier main.cf ajouter les lignes manquantes
```
smtpd_recipient_restrictions =
   permit_mynetworks,
   permit_sasl_authenticated,
   reject_unauth_destination,
   check_policy_service unix:private/policyd-spf
```

ensuite relancer le service postfix

Pour tester le bon fonctionnement de spf utilisé 
```
dig l2-4.ephec-ti.be TXT @localhost
```

# Installation Opendkim

Tous d'abord installer le packet opendkim avec la commande
```
sudo apt install opendkim opendkim-tools
```

Ensuite ajouté l'utilisateur postfix au groupe opendkim grâce à la commande
```
sudo gpasswd -a postfix opendkim
```

Dans le fichier /etc/opendkim.conf décommenté les lignes
```
Canonicalization   simple
Mode               sv
SubDomains         no
```
et remplacer simple par relaxed/simple

Ensuite sous la ligne #ADSPAction continue ou SubDomains  no si la premiere n'existe pas ajouté
```
AutoRestart         yes
AutoRestartRate     10/1M
Background          yes
DNSTimeout          5
SignatureAlgorithm  rsa-sha256
```

À la fin de ce fichier rajouté
```
# Remember to add user postfix to group opendkim
UserID             opendkim

# Map domains in From addresses to keys used to sign messages
KeyTable           refile:/etc/opendkim/key.table
SigningTable       refile:/etc/opendkim/signing.table

# Hosts to ignore when verifying signatures
ExternalIgnoreList  /etc/opendkim/trusted.hosts

# A set of internal hosts whose mail should be signed
InternalHosts       /etc/opendkim/trusted.hosts
```

Créer ensuite une structure de répertoires pour OpenDKIM
```
sudo mkdir /etc/opendkim 
sudo mkdir /etc/opendkim/keys
```

Il faut alors changer le propriétaire de root à opendkim et s'assuer que seul l'utilisateur opendkim puisse lire et écrire dans le répertoires des clés
```
sudo chown -R opendkim:opendkim /etc/opendkim 
sudo chmod go-rw /etc/opendkim/keys
```

Créé ensuite une table de signature 
```
 /etc/opendkim/signing.table
```

Ajouté dans ce fichier 
```
*@l2-4.ephec-ti.be default._domainkey.l2-4.ephec-ti.be
```

ensuite créér la table des clés
```
/etc/opendkim/key.table
```

Ajouter dedans
```
default._domainkey.your-domain.com     your-domain.com:default:/etc/opendkim/keys/your-domain.com/default.private
```

Créé le fichié 
```
/etc/opendkim/trusted.hosts
```

Ajouté dedans
```
127.0.0.1
localhost

*.your-domain.com
```

On va ensuite générer les paires de clés pour cela créé un dossier 
```
mkdir /etc/opendkim/keys/your-domain.com
```

Et générer les clés avec 
```
sudo opendkim-genkey -b 2048 -d your-domain.com -D /etc/opendkim/keys/your-domain.com -s default -v
```

On va alors faire de opendkim le propriétaire de la clé privé
```
chown opendkim:opendkim /etc/opendkim/keys/your-domain.com/default.private
```

Affiché ensuite la clé public en utilisant 
```
cat /etc/opendkim/keys/your-domain.com/default.txt
```

La chaine de caractère après le "p" est la clé public

Faite alors un enregistrement TXT dans votre DNS externe en ajoutant default._domainkey
```
default._domainkey      IN      TXT     (  "v=DKIM1; h=sha256; k=rsa; "
          "p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAyqYJ6nTsrfVcLGzPyFPus2feXP04K02SUsbZqVwkse7rYWI3KUCAbq3bA8Q2mLECPYsBJcdfF7DXjf42JfKu7he3UqXGXKH6Y4P3eMb7ghMk5N7NpwRXCoNs8syKQ4TIdfPOhu90jRkKJc9U2MXkUp02Nt0cvcsM0qHo+u1EgPknqJQGPSi0dc5iCrfnpzrxvH4dWmBiRW9hlv"
          "0hd+4viEKEHVYG/jHIJeWF6Ra8IjVuSam3Qbe0eAk1UtBjtoHQUXHWBbwFdb6LM5z6TmLEZ5dWJf82UPvmwQZ+/Zck0Z3NKL6DsMem2+g3zjzSv2xOOWz1kWrtdl1uBgLWUFX1+wIDAQAB" )  ; ----- DKIM key default for l2-4.ephec-ti.be
```

Pour tester la clé DKIM utilisé la commande
```
opendkim-testkey -d your-domain.com -s default -vvv
```


Si vous obtener la réponse
``` 
opendkim-testkey: using default configfile /etc/opendkim.conf
opendkim-testkey: checking key 'default._domainkey.your-domain.com'
opendkim-testkey: key secure
opendkim-testkey: key OK
```

Ces que tous va bien

# Installation DMARC

Tous d'abord installé le packet opendmarc
```
apt-get install opendmarc
```

Dans le fichier de zone du dns externe ajouter 
```
_dmarc TXT ( "v=DMARC1;p=quarantine;sp=quarantine;pct=100;adkim=r;aspf=r;fo=1;ri=86400;rua=mailto:dmarc@example.com;ruf=mailto:dmarc@example.com;rf=afrf" )
```

Allé dans le fichier /etc/opendmarc.conf et ajouté
```
AuthservID mail.example.com
PidFile /var/run/opendmarc.pid #Debian default
RejectFailures false
Syslog true
TrustedAuthservIDs mail.example.com,mail2.example.com
UMask 0002
UserID opendmarc:opendmarc
IgnoreHosts /etc/opendmarc/ignore.hosts
HistoryFile /var/run/opendmarc/opendmarc.dat
#for testing:
SoftwareHeader true
```

Créé les fichié d'exclusion
```
mkdir /etc/opendmarc/
nano /etc/opendmarc/ignore.hosts
```

Et ajouté 
```
localhost
10.0.0.0/24
```

Maintenant dans le fichier opendmarc ajouté
```
SOCKET="inet:54321@localhost"
```

Ensuite démaré le service opendmarc
```
service opendmarc start
```

Dans le fichier /etc/postfix/main.cf ajouté 
```
smtpd_milters = inet:localhost:12345,inet:localhost:54321
non_smtpd_milters = $smtpd_milters
```

On doit ensuite relancé Postfix
```
service postfix reload
```

Pour tester l'enregistrement DMARC allé sur https://dmarcian.com/dmarc-inspector/?domain=skyminds.net ou avec la commande
```
dig txt +short _dmarc.l2-4.ephec-ti.be
```

# Installation SpamAssassin

Tout d'abord installé spamAssassin
```
apt-get install spamassassin spamc
```

Ajouté les utilisateurs SpamAssassin
```
groupadd spamd
useradd -g spamd -s /bin/false -d /var/log/spamassassin spamd
mkdir /var/log/spamassassin
chown spamd:spamd /var/log/spamassassin
```

Ensuite édité le fichier /etc/default/spamassassin avec
```
# Change to one to enable spamd
ENABLED=1

SAHOME="/var/log/spamassassin/"

# Options
# See man spamd for possible options. The -d option is automatically added.

# SpamAssassin uses a preforking model, so be careful! You need to
# make sure --max-children is not set to anything higher than 5,
# unless you know what you're doing.

OPTIONS="--create-prefs --max-children 5 --helper-home-dir --username spamd \
-H ${SAHOME} -s ${SAHOME}spamd.log"

# Cronjob
# Set to anything but 0 to enable the cron job to automatically update
# spamassassin's rules on a nightly basis
CRON=1
```

Lancer le deamon SpamAssassin avec la commande 
```
service spamassassin start
```

spamAssassin va alors lancer un service en arrière plan, on va donc utiliser la commande netstat pour voir si spamAssassin fonctionne correctement
```
netstat -nlp4 | grep spam
```

Dans le fichier /etc/postfix/master.cf ajouté
```
spamassassin unix -     n       n       -       -       pipe
        user=spamd argv=/usr/bin/spamc -f -e  
        /usr/sbin/sendmail -oi -f ${sender} ${recipient}
```

Configurer SpamAssassin pour marquer les messages en spam
dans le fichier /etc/spamassassin/local.cf décomenté la ligne rewrite_header
```
#   Add *****SPAM***** to the Subject header of spam e-mails
#
# rewrite_header Subject *****SPAM*****
rewrite_header Subject [***** SPAM _SCORE_ *****]
```

Ensuite redemaré le service spamAssassin 

Pour le tester envoyer un mail avec le body suivent depuis l'exterieur
```
XJS*C4JDBQADN1.NSBN3*2IDNEN*GTUBE-STANDARD-ANTI-UBE-TEST-EMAIL*C.34X
```
Celui devrais être conssidéré comme spam