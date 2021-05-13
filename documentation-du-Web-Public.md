# Organisation des configurations
Ceci est le fichier de configuration principal d'Apache. Voici l'organisation des fichiers de configuration au sein d'Apache. Pour une question de facilité et de cohérence cette mise en place ne sera pas changée

      /etc/apache2/
      |-- apache2.conf
      |       `--  ports.conf
      |-- mods-enabled
       |       |-- *.load
       |       `-- *.conf
       |-- conf-enabled
       |       `-- *.conf
       `-- sites-enabled
               `-- *.conf
apache2.conf est le fichier de configuration principal (celui-ci). Il inclut les autres fichiers de configuration.
ports.conf est le fichier de configuration qui définit quels sont les ports à l'écoute. Ceux-ci sont modifiables (dans notre cas ils ne l'ont pas été).
Les fichiers de configuration contenus dans les dossiers mods-enabled/, conf-enabled and sites-enabled/ contiennent les configurations qui gèrent les modules.    
Dans notre cas, nous avons modifié le dossier /sites-available. Dans ce dossier se trouve une configuration par défaut (000-default.conf) que nous avons désactivé à l'aide de la commande: a2dissite 000-default.conf.
Ensuite, nous avons créer un fichier de configuration sites_woody.conf que nous avons activé avec la commande: a2ensite sites_woody.conf.

# Maintenance
## Procédure pour mettre à jour le(s) logiciel(s) serveur
## Procédure en cas d'ajout d'un nouvel utilisateur
## Procédure en de départ d'un employé
## Procédure en cas d'ajout d'une nouvelle page web
# Troubleshooting
## Procédure et collecte d'information
## Erreur fréquentes