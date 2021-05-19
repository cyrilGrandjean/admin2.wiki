# Etat de fonctionnement
## Etape de configuration
- [x] Créer le dockerfile sur base de l'image officiel de bind.
- [x] Créer un dossier nommer bind.
    - [x] Créer le fichier named.conf (inclue les autres fichiers)
    - [x] Créer le fichier named.conf.options (options de base pour bind)
    - [x] Créer le fichier named.conf.external (fichier qui gere la view externe)
    - [x] Créer le fichier named.conf.log (fichier options pour les logs)
    - [x] Créer le fichier db.l2-4.ephec-ti.be (fichier de zone externe)

## Configuration
### Dockerfile
l'image du Dockerfile est basée sur [`internetsystemsconsortium/bind9:9.16`](https://hub.docker.com/_/bind9) qui est l'image officiel de bind9.

Le Dockerfile copy les fichiers suivant:
* [`named.conf`](https://github.com/cyrilGrandjean/admin2/blob/dev/DNS/bind/named.conf)
* [`named.conf.options`](https://github.com/cyrilGrandjean/admin2/blob/dev/DNS/bind/named.conf.options)
* [`named.conf.external`](https://github.com/cyrilGrandjean/admin2/blob/dev/DNS/bind/named.conf.external)
* [`db.l2-4.ephec-ti.be`](https://github.com/cyrilGrandjean/admin2/blob/dev/DNS/bind/db.l2-4.ephec-ti.be)
* [`named.conf.log`](https://github.com/cyrilGrandjean/admin2/blob/dev/DNS/bind/named.conf.log)

```dockerfile
FROM internetsystemsconsortium/bind9:9.16

RUN apt-get update
RUN apt-get install -y dnsutils
COPY bind /etc/bind/
RUN mkdir -p /log/bind
RUN chown -R bind:bind /log/bind
RUN chmod 775 -R /log/bind
CMD /usr/sbin/named -f -c /etc/bind/named.conf -u bind
```
### named.conf
```
// This is the primary configuration file for the BIND DNS server named.
//
// Please read /usr/share/doc/bind9/README.Debian.gz for information on the
// structure of BIND configuration files in Debian, *BEFORE* you customize
// this configuration file.

include "/etc/bind/named.conf.options";
include "/etc/bind/named.conf.external";
include "/etc/bind/named.conf.log";
```
### named.conf.options
```
options {
    directory "/var/cache/bind";
    listen-on port 53{ any; };

    allow-recursion {
        none;
    };
    allow-transfer {
        none;
    };
    allow-update {
        none;
    };
    forwarders {
        1.1.1.1;
        1.0.0.1;
    };

    dnssec-validation auto;
    auth-nxdomain no;
};
```
### named.conf.external
```
view external {
    match-clients { any; };
    allow-query {any;};
    zone "l2-4.ephec-ti.be" IN {
        type master;
        file "/etc/bind/db.l2-4.ephec-ti.be";
    };
};
```
### db.l2-4.ephec-ti.be
```
$ORIGIN l2-4.ephec-ti.be.     ;designates the start of this zone file in the namespace
$TTL 86400                   ; default time to live

@ IN SOA l2-4.ephec-ti.be. admin.l2-4.ephec-ti.be. (
        2021032801  ; serial number
        21600       ; Refresh
        3600        ; Retry
        1209600     ; Expire
        86400       ; Min TTL
        )

@       IN      NS      ns.l2-4.ephec-ti.be.
@       IN      MX      10 mail.l2-4.ephec-ti.be.
@	    IN      A       135.125.101.209


ns      IN     A        135.125.101.209
www     IN     A        135.125.101.209
b2b     IN     CNAME    www
mail   IN     A         135.125.101.209
```
### named.conf.log
```
logging {
    channel "requetes" {
    file "/log/bind/queries.log" size 10m;
    print-time yes;
    print-category yes;
    };
category queries { "requetes"; };

    channel "securite" {
    file "/log/bind/securite.log" size 5m;
    print-category yes;
    print-severity yes;
    print-time yes;
    };
category security { "securite"; };

    channel "global" {
    file "/log/bind/global.log" size 5m;
    print-category yes;
    print-severity yes;
    print-time yes;
    };
category general { "global"; };

    channel "configuration" {
    file "/log/bind/config.log" size 5m;
    print-category yes;
    print-severity yes;
    print-time yes;
    };
category config { "configuration"; };

};
```