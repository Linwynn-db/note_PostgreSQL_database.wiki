### Droit Globaux  
Donner un droit :  
```
GRANT USAGE ON SCHEMA unschema TO utilisateur ;
GRANT SELECT,DELETE,INSERT ON TABLE matable TO utilisateur ;
```
retirer un droit :  
```
REVOKE UPDATE ON TABLE matable FROM utilisateur ;
```
Droits spécifiques pour chaque type d’objets : 
```
ALTER DEFAULT PRIVILEGES IN SCHEMA [...]
ALTER DEFAULT PRIVILEGES FOR ROLE [...]
```
Avoir le droit de donner le droit :  
```
WITH GRANT OPTION
```

Le groupe implicite : `public`
Schéma par défaut : public, **(<= 14)!**
```
REVOKE ALL ON SCHEMA public FROM public ;
```

- De base seul de propriétaire de l'object à des droits dessus + superuser
pour donner les droit il utilise GRANT :  
```
GRANT droits ON type_objet nom_objet TO role
```
- Basique : les droit dépende de l'objet, le droit SELECT sur une fonction ne marche pas, car la fonction ne se lit pas, elle s'exécute.
tous les type de droit :  https://docs.postgresql.fr/current/sql-grant.html  

Il faut donner les droits aux différents objets séparément. 
Le droit ALL sur une base de données donne tous les droits sur la base de données **Mais** pas sur les objets à l'intérieur :  
```
b1=# CREATE ROLE u20 LOGIN;
CREATE ROLE
b1=# CREATE ROLE u21 LOGIN;
CREATE ROLE
b1=# \c b1 u20
You are now connected to database "b1" as user "u20".
b1=> CREATE SCHEMA s1;
ERROR: permission denied for database b1
b1=> \c b1 postgres
You are now connected to database "b1" as user "postgres".
b1=# GRANT CREATE ON DATABASE b1 TO u20;
GRANT
b1=# \c b1 u20
You are now connected to database "b1" as user "u20".
b1=> CREATE SCHEMA s1;
CREATE SCHEMA
b1=> CREATE TABLE s1.t1 (c1 integer);
CREATE TABLE
b1=> INSERT INTO s1.t1 VALUES (1), (2);
INSERT 0 2
b1=> SELECT * FROM s1.t1;
c1
----
1
2
b1=> \c b1 u21
You are now connected to database "b1" as user "u21".
b1=> SELECT * FROM s1.t1;
ERROR: permission denied for schema s1
LINE 1: SELECT * FROM s1.t1;
^
b1=> \c b1 u20
You are now connected to database "b1" as user "u20".
b1=> GRANT SELECT ON TABLE s1.t1 TO u21;
GRANT
b1=> \c b1 u21
You are now connected to database "b1" as user "u21".
b1=> SELECT * FROM s1.t1;
ERROR: permission denied for schema s1
LINE 1: SELECT * FROM s1.t1;
^
b1=> \c b1 u20
You are now connected to database "b1" as user "u20".
b1=> GRANT USAGE ON SCHEMA s1 TO u21;
GRANT
b1=> \c b1 u21
You are now connected to database "b1" as user "u21".
b1=> SELECT * FROM s1.t1;
c1
----
1
2
b1=> INSERT INTO s1.t1 VALUES (3);
ERROR: permission denied for relation t1
```

Le problème de ce fonctionnement est qu’il faut indiquer les droits pour chaque utilisateur, ce qui peut devenir difficile et long. Imaginez avoir à donner le droit SELECT sur les 400 tables d’un schéma... Il est néanmoins possible de donner les droits sur tous les objets d’un certain type dans un schéma.
Voici un exemple :
```
GRANT SELECT ON ALL TABLES IN SCHEMA s1 to u21;
```

> Notez aussi que, lors de la création d’une base, PostgreSQL ajoute automatiquement un schéma nommé public. Avant la version 15, tous les droits sont donnés sur ce schéma à un pseudo‑rôle, lui aussi appelé public, et dont tous les rôles existants et à venir sont membres d’office. À partir de la version 15, le schéma public appartient au propriétaire de la base et aucun droit par défaut n’est donné aux autres utilisateurs.

avant la version 15, il faut donc penser à enlever les droits à public.  

il est possible d’ajouter des droits pour des objets qui n’ont pas encore été créés. En fait, la commande `ALTER DEFAULT PRIVILEGES` permet de donner des droits par défaut à certains rôles.  
De cette façon, sur un schéma qui a tendance à changer fréquemment, il n’est plus nécessaire de se préoccuper des droits sur les objets.
```
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT ON TABLES TO public ;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT INSERT ON TABLES TO utilisateur ;
```

rappel : ` WITH GRANT OPTION`pour donner le droit de donner des droit.
### Crée les droits
### les afficher
– Colonne *acl sur les tables systèmes  
– datacl pour pg_database  
– relacl pour pg_class  
– Codage role1=xxxx/role2 (format aclitem)  
– role1 : rôle concerné par les droits  
– xxxx : droits parmi xxxx  
– role2 : rôle qui a donné les droits  
– Sous psql :  
– \dp et \z  
– df, \dconfig+ etc.  
Les colonnes *acl des catalogues systèmes indiquent les droits sur un objet. le contenu est de type : -rwadx
liste : 
```
– r pour la lecture (SELECT) ;
– w pour les modifications (UPDATE) ;
– a pour les insertions (INSERT) ;
– d pour les suppressions (DELETE) ;
– D pour la troncation (TRUNCATE) ;
– x pour l’ajout de clés étrangères ;
– t pour l’ajout de triggers ;
– X pour l’exécution de routines ;
– U pour l’utilisation (d’un schéma par exemple) ;
– C pour la création d’objets permanents (tables ou vues par exemple) ;
– c pour la connexion (spécifique aux bases de données) ;
– T pour la création d’objets temporaires (tables ou index temporaires) ;
– s pour la modification d’un paramètre superutilisateur avec SET ;
– A pour la modification d’un paramètre avec ALTER SYSTEM.
```

### droits sur les métadonnées  
– Seul le propriétaire peut changer la structure d’un objet  
– le renommer  
– le changer de schéma ou de tablespace  
– lui ajouter/retirer des colonnes  
– Un seul propriétaire  
– peut être un utilisateur ou un groupe  
– REASSIGN OWNER / DROP OWNED  

