# Maintenance du VPS
## gestion des packages
- `apt update`: Mets à jour la base de données des packages locale. Nécessaire avant un upgrade ou install.
- `apt upgrade`: Mets à jour les packages installés sur le système.
- `apt install <nom>`: Installe un nouveau package dans le système.
- `apt remove <nom>`: Efface un package du système.
- `apt search <recherche>`: Recherche un package par son nom ou description.
# Guide de déploiement
## instalation des prérequis
### Docker 
Suivez les instruction qui se trouve [ici](https://docs.docker.com/engine/install/debian/).
### Docker-compose
effectuer les commandes suivantes pour l’installation de docker-compose:
```
sudo curl -L https://github.com/docker/compose/releases/download/1.25.3/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```
### make
effectuer les commandes suivantes pour l’installation de make:
```
sudo apt update
sudo apt install build-essential
```
## installation de tout le repository github
```
git clone -b dev https://github.com/cyrilGrandjean/admin2
```
## lancement des services 
Rentre dans le dossier admin2
```
cd /admin2
```
Modifier le fichier .env avec les données et vos informations.
Avant de lancer il faut d'abord construire tout les images qui vont être utiliser. Effectuer la commande suivante dans le dossier /admin2
```
make build
```
Lancer les différents services, en effectuant la commande suivante dans le dossier /admin2
```
make up
```