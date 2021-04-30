![shema reseaux](https://github.com/cyrilGrandjean/admin2/blob/WIKI/schema.png)
**Web Public:**
* Sans certificat SSL:
  - Un utilisateur fait une requête sur le port 80. Si il utilise le nom de serveur www.l2-4.ephec-ti.be, Le DNS redirigera le client vers le site vitrine de woody toys.
  - Un client fait une requête sur le port 80. Si il utilise le nom de serveur b2b.l2-4.ephec-ti.be, le DNS redirigera l'utilisateur vers le site partenaire de woody toys.
  - La base de données est disponible sur le port 3306. Elle communique avec le site partenaire de woody toys (b2b.l2-4.ephec-ti.be).
* Avec certificat SSL:  
  - Un utilisateur fait une requête sur le port 443. Si il utilise le nom de serveur www.l2-4.ephec-ti.be, Le DNS redirigera le client vers le site vitrine de woody toys. 
  - Un client fait une requête sur le port 443. Si il utilise le nom de serveur b2b.l2-4.ephec-ti.be, le DNS redirigera le client vers le site partenaire de woody toys.
  - La base de données est disponible sur le port 3306. Elle communique avec le site partenaire de woody toys (b2b.l2-4.ephec-ti.be).
***
**Réseau interne:**
- Un employé sur le LAN est redirigé par le proxy HTTP vers le Cache/Forwarder qui redirige l'employé vers l'ERP. L'ERP permet de gérer les contacts avec les clients, les commandes ainsi
**VoIP:**
- Chaque département de Woody Toys possède une téléphone VoIP (ou softphone pour la secrétaire)   