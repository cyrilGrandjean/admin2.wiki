# Etat de fonctionnement
## Etat de configuration du Réseau Interne

### Etat de fonctionnement

### Etape de configuration 
- [x] Créer le dockerfile sur base de l'image officiel de bind. (cfr configuration DNS public: [dockerfile](https://github.com/cyrilGrandjean/admin2/wiki/Etat-de-configuration-du-DNS-Public#dockerfile))
- [x] Créer un dossier nommer bind.
	- [x]  Créer le fichier named.conf (inclue les autres fichiers) (cfr configuration DNS public: [namedconf](https://github.com/cyrilGrandjean/admin2/wiki/Etat-de-configuration-du-DNS-Public#namedconf))
	- [x]  Créer le fichier named.conf.options (options de base pour bind) (cfr configuration DNS public: [namedconfoption](https://github.com/cyrilGrandjean/admin2/wiki/Etat-de-configuration-du-DNS-Public#namedconfoptions))
	- [x]  créé le fichier named.conf.internal
	- [x]  créé le fichier db.local
- [x] ajout d'un fichier "index.php" dans "admin2/web/intranet"
- [x] Ajout dans le fichier "admin2/web/sites_woody.conf" du virtual Host
- [x] Ajout d'une table dans "admin2/database/woody.sql" et insertion de donnée
- [x] créé un Dockerfile par défault reprenant les commades utiles de base
	
	
# Configuration DNS interne
### named.conf.internal
```
acl internal_ips {							// liste des ips ayant accès au local
    localhost;
    192.168.0.0/24;
};

view internal {
    match-clients { internal_ips; };		// accept les requetes des ips définis
    allow-recursion { internal_ips; };		// autorise la récursion des ips définis
    recursion yes;
    zone "local" IN {						// lien à la zone interne
        type master;
        file "/etc/bind/db.local";
    };
};
```

### db.local

```
$ORIGIN local.   ; default zone domain
$TTL 86400        ; default time to live

@ IN SOA local. admin.local. (
        2021032802  ; serial number
        21600       ; Refresh
        3600        ; Retry
        1209600      ; Expire
        86400       ; Min TTL
        )

@	 IN      NS      ns.local.
@        IN      A       192.168.30.2

ns       IN      A        192.168.30.2

;web
www      IN      A        192.168.30.3
intranet IN      A        192.168.30.3

;voip
sio	 IN      A        192.168.30.4
_sip._udp   SRV     0   0   5060    sip
_sip._tcp   SRV     0   0   5060    sip

;mail
mail	 IN      A        192.168.30.5
```

## Configuration intranet
### Le site
#### page dynamique index.php

```
<?php
try { 
    $objetPdo = new PDO('mysql:host=192.168.10.2;dbname=woody;charset=utf8', 'root', 'root');
    echo "connect OK";
    $pdoStat = $objetPdo->prepare('SELECT * FROM commandes');
    $request = $pdoStat->execute();
    $commandes = $pdoStat->fetchAll();

} catch (PDOException $e) {
    echo $e;
}
?>

<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8"/>
    <title>Woody Toys</title>
  </head>
  <body>
    <h1>Intranet Woody Toys</h1>
    <h2>Commandes:</h2>
    <div id="commandes">
    <?php
    foreach ($commandes as $commande) {
        echo "<li>" . $commande['nom'] . " " . $commande['client'] . " " . $commande['prix'] . "</li>";
      }
    ?>
    </div>
    <h2>le Produit</h2>
    <form action="#" method="post">
      <p>
        <label for="nom">Produit</label>
        <input type="text" id="nom" name="nom" placeholder="Mathioux">
      </p>
      <p>
        <label for="client">nom client</label>
        <input type="text" id="client" name="client" placeholder="Licorne">
      </p>
      <p>
        <label for="prix">prix Produit</label>
        <input type="int" id="prix" name="prix" placeholder="100">
      </p>
      <p>
        <input type="submit" value="Enregistrer">
      </p>
    </form>
    <?php
      if (isset($_POST['nom'], $_POST['client'], $_POST['prix'])){
        $requete_insertion = $objetPdo -> prepare('INSERT INTO commandes(nom, client, prix) VALUES (:n, :p, :r)');
        $requete_insertion -> execute(array(
          'n' => $_POST["nom"],
          'p' => $_POST["client"],
          'r' => $_POST["prix"]
        ));
      }
    ?>
  </body>
</html>
```
	
## Virtual Host
```
<VirtualHost *:80>
        ServerAdmin he201775@students.ephec.be
        ServerName intranet.local
        ServerAlias www.intranet.local
        DocumentRoot /var/www/html/intranet
        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined
        <Directory /var/www/html/intranet>
                Options -Indexes +FollowSymLinks
                AllowOverride All
        </Directory>
</VirtualHost>
```

## Base de Donnée
```
CREATE TABLE commandes (
  id int AUTO_INCREMENT,
  nom varchar(255) NOT NULL,
  client varchar(255) NOT NULL,
  prix int NOT NULL,
  PRIMARY KEY (id)
);

INSERT INTO commandes (id, nom, client, prix) VALUES
(1, 'ourson', 'Quentin', 2),
(2, 'licorne', 'Cyril', 5000);
```

## configuration employes
### Dockerfile
```
  
FROM ubuntu:focal

RUN apt-get update

# dns
RUN apt-get install -y dnsutils
#mail
RUN apt-get install -y mailutils
RUN apt-get install -y mutt
#voip
RUN apt-get install -y iputils-ping
RUN apt-get install -y sip-dev
#web
RUN apt-get install -y curl
RUN apt-get install -y lynx

CMD ["bash"]
```