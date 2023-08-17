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

### Crée les droits
### les afficher
### droits sur les métadonnées
