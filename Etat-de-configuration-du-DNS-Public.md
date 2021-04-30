# Etat de fonctionnement
## Dockerfile
l'image du Dockerfile est basée sur `internetsystemsconsortium/bind9:9.16` qui est l'image officiel de bind9.

Le Dockerfile copy les fichiers suivant:
* `named.conf`
* `named.conf.options`
* `named.conf.external`
* `db.l2-4.ephec-ti.be`