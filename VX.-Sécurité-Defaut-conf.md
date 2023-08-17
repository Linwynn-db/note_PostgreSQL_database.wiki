### Droit par défaut :
Un utilisateur standard peut :  
1. accéder à toutes les bases de données (CONNECT)
2. CREATE :  
2.1 créer des objet dans le schéma public de toute les base de données (version < 15)
3. SELECT voir les données de ses tables
4. INSERT, UPDATE, DELETE, TRUNCATE
5. TEMP : créer des objets temporaires
7. CREATE, USAGE ON LANGUAGE :  créer des fonctions
8. EXECUTE : exécuter des fonctions définies par d'autres dans le schéma public  

Les droit ce trouve dans ``pg_hba.conf``  

1. Supprimer le droit de connection CONNECT au base de données au utilisateur :  
``REVOKE CONNECT ON DATABASE nom_base FROM nom_utilisateur ;``  

2.1 
