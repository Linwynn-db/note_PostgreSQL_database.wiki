## Les rôles Postgre : 

liste des roles disponible grâce à la cammande pg_roles
```
postgres=# \x
Expanded display is on.
postgres=# SELECT * FROM pg_roles LIMIT 3;

# aide sur les information trouver : 

# rolname, le nom du rôle ;
# rolsuper, le rôle a‑t‑il l’attribut SUPERUSER ? ;
# rolinherit, le rôle hérite‑t‑il automatiquement des droits des rôles dont il est membre ? ;
# rolcreaterole, le rôle a‑t‑il le droit de créer des rôles ? ;
# rolcreatedb, le rôle a‑t‑il le droit de créer des bases ? ;
# rolcanlogin, le rôle a‑t‑il le droit de se connecter ? ;
# rolreplication, le rôle peut‑il être utilisé dans une connexion de réplication ? ;
# rolconnlimit, limite du nombre de connexions simultanées pour ce rôle (0 indiquant « pas
de connexions possibles », -1 permet d’indiquer qu’il n’y a pas de limite en dehors de la valeur
du paramètre max_connections) ;
# rolpassword, mot de passe du rôle (non affiché) ;
# rolvaliduntil, date limite de validité du mot de passe ;
# rolbypassrls, le rôle court‑circuite‑t‑il les droits sur les lignes ? ;
# rolconfig, configuration spécifique du rôle ;
# oid, identifiant système du rôle.
```

autre vue via la commande `\du` psql :  
```
postgres=# \du
```  

### Creationde rôle : 
SQL: CREATE ROLE  
droit nécessaire : SUPERUSER ou CREATEROLE  

Les options :  
```
– SUPERUSER, pour que le nouveau rôle soit superutilisateur (autrement dit, ce rôle a le droit de
tout faire une fois connecté à une base de données) ;
– CREATEDB, pour que le nouveau rôle ait le droit de créer des bases de données ;
– CREATEROLE, pour que le nouveau rôle ait le droit de créer un rôle ;
– INHERIT, pour que le nouveau rôle hérite automatiquement des droits des rôles dont il est
membre ;
– LOGIN, pour que le nouveau rôle ait le droit de se connecter ;
– REPLICATION, pour que le nouveau rôle puisse se connecter en mode réplication ;
– BYPASSRLS, pour que le nouveau rôle puisse ne pas être vérifié pour les sécurités au niveau
ligne ;
– CONNECTION LIMIT, pour limiter le nombre de connexions simultanées pour ce rôle ;
– PASSWORD, pour préciser le mot de passe de ce rôle ;
– VALID UNTIL, pour indiquer la date limite de validité du mot de passe ;
– IN ROLE, pour indiquer à quel rôle ce rôle appartient ;
– IN GROUP, pour indiquer à quel groupe ce rôle appartient ;
– ROLE, pour indiquer les membres de ce rôle ;
– ADMIN, pour indiquer les membres de ce rôles (les nouveaux membres ayant en plus la possi‑
bilité d’ajouter d’autres membres à ce rôle) ;
– USER, pour indiquer les membres de ce rôle ;
– SYSID, pour préciser l’identifiant système, mais est ignoré.
```
Par defaut aucun attribut est attribuer.  

ex : 
```
postgres=# CREATE ROLE u3;
CREATE ROLE
postgres=# CREATE ROLE u4 CREATEROLE;
CREATE ROLE
postgres=# CREATE ROLE u5 LOGIN IN ROLE u2;
CREATE ROLE
postgres=# CREATE ROLE u6 ROLE u5;
CREATE ROLE
postgres=# \du
List of roles
-[ RECORD 1 ]----------------------------------------------------------
Role name | postgres
Attributes | Superuser, Create role, Create DB, Replication, Bypass RLS
Member of | {}
-[ RECORD 2 ]----------------------------------------------------------
Role name | u1
Attributes |
Member of | {}
-[ RECORD 3 ]----------------------------------------------------------
Role name | u2
Attributes | Create DB
Member of | {}
-[ RECORD 4 ]----------------------------------------------------------
Role name | u3
Attributes | Cannot login
Member of | {}
-[ RECORD 5 ]----------------------------------------------------------
Role name | u4
Attributes | Create role, Cannot login
Member of | {}
-[ RECORD 6 ]----------------------------------------------------------
Role name | u5
Attributes |
Member of | {u2,u6}
-[ RECORD 7 ]----------------------------------------------------------
Role name | u6
Attributes | Cannot login
Member of | {}
```

`createuser` est une commande qui permet d'exécuter la commande CREATE ROLE, par defaut LOGIN, --echo pour voir la requête.

```
$ createuser u11
Shall the new role be a superuser? (y/n) n
Shall the new role be allowed to create databases? (y/n) y
Shall the new role be allowed to create more new roles? (y/n) n
```

### Suppression de rôle 
SQL : DROP ROLE  
nécessite : SUPERUSER ou CREATEROLE ; Le rôle doit exister, le rôle ne possède pas d'objet

`REASSIGN OWNED` et `DROP OWNED`  pour changer les propriétaire des objets 

Un rôle qui n'a pas SUPERUSER ne peux pas supprimer un SUPERUSER.  

`dropuser` : Outils similaire à `createuser` mais pour la supression

### Modifier un rôle : 
SQL : ALTER ROLE  
modification possible :  
```
– son nom ;
– son mot de passe ;
– sa limite de validité ;
– ses attributs :
    – SUPERUSER 
    – CREATEDB ;
    – CREATEROLE ;
    – CREATEUSER ;
    – INHERIT ;
    – LOGIN ;
    – REPLICATION ;
    – BYPASSRLS.
```

L'operation peut ce faire sur un rôle en cours d'utilisation  

syntax : 
```
ALTER ROLE rôle SET paramètre TO valeur;
```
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