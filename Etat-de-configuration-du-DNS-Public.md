# Etat de fonctionnement
## Dockerfile
l'image du Dockerfile est basée sur `internetsystemsconsortium/bind9:9.16` qui est l'image officiel de bind9.

Le Dockerfile copy les fichiers suivant:
* [`named.conf`](https://github.com/cyrilGrandjean/admin2/blob/dev/DNS/bind/named.conf)
* [`named.conf.options`](https://github.com/cyrilGrandjean/admin2/blob/dev/DNS/bind/named.conf.options)
* [`named.conf.external`](https://github.com/cyrilGrandjean/admin2/blob/dev/DNS/bind/named.conf.external)
* [`db.l2-4.ephec-ti.be`](https://github.com/cyrilGrandjean/admin2/blob/dev/DNS/bind/db.l2-4.ephec-ti.be)
* [`named.conf.log`](https://github.com/cyrilGrandjean/admin2/blob/dev/DNS/bind/named.conf.log)

```

```