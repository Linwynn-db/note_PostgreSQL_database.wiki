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

La configuration spécifique de chaque rôle surcharge toute configuration reçue sur la ligne de commande du processus postgres père ou du fichier de configuration postgresql.conf, mais aussi la configuration spécifique de la base de données où le rôle est connecté.  

L’ajout d’une configuration avec ALTER ROLE sauvegarde le paramétrage mais ne l’applique pas immédiatement. Il n’est appliqué que pour les prochaines connexions. 
```
ALTER ROLE u2 SET work_mem TO '20MB';
ALTER ROLE
postgres=> SHOW work_mem;
work_mem
----------
4MB
postgres=> \c - u2
You are now connected to database "postgres" as user "u2".
postgres=> SHOW work_mem;
work_mem
----------
20MB
```
Cette configuration est présente même après un redémarrage du serveur. 

Elle n’est pas enregistrée dans le fichier de configuration postgresql.conf mais dans un catalogue système appelé `pg_db_role_setting`  

Il est aussi possible de configurer un paramétrage spécifique pour un utilisateur et une base donnés :  
```
postgres=# ALTER ROLE u2 IN DATABASE b1 SET work_mem to '10MB';
```

Après sa création, il est toujours possible d’ajouter et de supprimer un rôle dans un autre rôle. 
Pour cela, il est possible d’utiliser les ordres GRANT et REVOKE : 
```
GRANT role_groupe TO role_utilisateur;
```
il est aussi possible de passer par la commande ALTER GROUP de cette façon :
```
ALTER GROUP role_groupe ADD USER role_utilisateur;
```

## Mot de passe sur les rôle :  

Il est recommander d'utiliser une methode d'authentification avec saisie du mot de passe,
>**création non sécurisé** :  
>```
>ALTER ROLE u1 PASSWORD 'supersecret';
>```
>Le mot de passe est chiffré en interne, et visible dans les sauvegardes avec `pg_dumpall -g`, ou dans la vue système `pg_authid`

>**Important**  
>Le mot de passe peut apparaître en clair dans les traces, Notamment si `log_min_duration_statement` vaut 0.
>```
>$ grep PASSWORD $PGDATA/log/traces.log
>psql - LOG: duration: 1.865 ms statement: ALTER ROLE u1 PASSWORD
>'supersecret';
>```
>La vue système pg_stat_activity ou l’extension pg_stat_statements, voire d’autres outils, sont susceptibles d’afficher la commande et donc le mot de passe en clair.  

> elever les trace : 
```
$ psql postgres
psql (13.0)
Type "help" for help.
postgres=# SET log_min_duration_statement TO -1;
SET
postgres=# SET log_statement TO none;
SET
postgres=# ALTER ROLE u1 PASSWORD 'supersecret';
ALTER ROLE
postgres=# \q
$ grep PASSWORD $PGDATA/log/postgresql-2012-01-10_093849.log
[rien]
```

Donc, il faut renseigner le mots de passe chifrés. Pour cela il faut utiliser psql `\password user1`  

dans les traces : 
```
ALTER USER u1 PASSWORD 'md5fb75f17111cea61e62b54ab950dd1268' ;
```
on peut crée le rôle depuis avec `createuser` :  
```
createuser --login --echo --pwprompt u1
```  

>De base le chffirement est "md5" < postegreSQL 11
Inconvénient du chiffrement MD5 est qu’il utilise le nom de l’utilisateur. En cas de changement du nom de l’utilisateur, il faudra de nouveau configurer le mot de passe pour que son stockage chiffré soit correct. Plus grave : la version chiffrée d’un même mot de passe est identique sur deux instances différentes pour un même nom d’utilisateur, ce qui ouvre la possibilité d’attaques par rainbow tables.  
De manière plus générale, l’algorithme MD5 est considéré comme trop faible de nos jours.  

Il faut donc mettre en place cram-sha-256, pas activé par defaut.  
Avec scram-sha-256, l’utilisateur peut être renommé sans ré‑entrer le mot de passe. Surtout, le même mot de passe entré plusieurs fois pour un même utilisateur, même sur la même instance, donnera des versions chiffrées à chaque fois différentes, mais interchangeables.  
```
SET password_encryption TO "scram-sha-256";
```