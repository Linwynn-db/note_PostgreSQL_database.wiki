### Information général : 

Les séquences sont des objets standards qui permettent de générer des séquences de valeur. Elles sont utilisées notamment pour générer un numéro unique pour un identifiant ou, plus rarement, pour disposer d'un compteur informatif, mis à jour au besoin.  

Le cache de la séquence a pour effet de générer un certain nombre de valeurs en mémoire afin de les mettre à disposition de la session qui a utilisé la séquence. Même si les valeurs pré-calculées ne sont pas consommées dans la session, elles seront consommées au niveau de la séquence. Cela peut avoir pour effet de créer des trous dans les séquences d'identifiants et de consommer très rapidement les numéro de séquence possibles. Le cache de séquence n'a pas besoin d'être ajusté sur des applications réalisant de petites transactions. Il permet en revanche d'améliorer les performances sur des applications qui utilisent massivement des numéros de séquences, notamment pour réaliser des insertions massives.  

### Syntax de création de séquence :  
```
REATE SEQUENCE nom [ INCREMENT incrément ]
[ MINVALUE valeurmin | NO MINVALUE ]
[ MAXVALUE valeurmax | NO MAXVALUE ]
[ START [ WITH ] début ]
[ CACHE cache ]
[ [ NO ] CYCLE ]
[ OWNED BY { nom_table.nom_colonne | NONE } ]
```

Le mot clé TEMPORARY ou TEMP permet de définir si la séquence est temporaire. Si tel est le cas, elle sera détruite à la déconnexion de l'utilisateur.  

Le mot clé INCREMENT définit l'incrément de la séquence, MINVALUE, la valeur minimale de séquence et MAXVALUE, la valeur maximale. START détermine la valeur de départ initiale de la séquance, c'est à dire juste après sa création. La clause CACHE détermine le cache de séquence. CYCLE permet d'indiquer au SGDB que la séquence peut reprendre son compte à MINVALUE lorsqu'elle aura atteint MAXVALUE. La clause NO CYCLE indique que le rebouclage de la séquence est interdit, PostgreSQL lèvera alors une erreur lorsque la séquence aura atteint son MAXVALUE. Enfin, la cause OWNED BY détermine l'appartenance d'une séquence à une colonne d'une table. Ainsi, si la colonne est supprimée, la séquence sera implicitement supprimée.  

Exemple :  
```
CREATE SEQUENCE testseq INCREMENT BY 1 MINVALUE 3 MAXVALUE 5 CYCLE START WITH 4;
SELECT nextval('testseq');
nextval
---------
4
SELECT nextval('testseq');
nextval
---------
5
SELECT nextval('testseq');
nextval
---------
3.

```

### Syntaxe de modification d'une séquence :  
```
ALTER SEQUENCE nom [ INCREMENT increment ]
[ MINVALUE valeurmin | NO MINVALUE ]
[ MAXVALUE valeurmax | NO MAXVALUE ]
[ START [ WITH ] début ]
[ RESTART [ [ WITH ] nouveau_début ] ]
[ CACHE cache ] [ [ NO ] CYCLE ]
[ OWNED BY { nom_table.nom_colonne | NONE } ]
```

On utilise ALTER SEQUENCE.  
La séquence peut être affectée à un nouveau propriétaire : 
```
ALTER SEQUENCE [ IF EXISTS ] nom OWNER TO nouveau_propriétaire
```
Elle peut être renommée : 
```
ALTER SEQUENCE [ IF EXISTS ] nom RENAME TO nouveau_nom
```
Enfin, elle peut être positionnée dans un nouveau schéma : 
```
ALTER SEQUENCE [ IF EXISTS ] nom SET SCHEMA nouveau_schema
```

### Syntax de suppression d'une séquence :  
```
DROP SEQUENCE [ IF EXISTS ] nom [, ...] [ CASCADE | RESTRICT ]
```

### Séquences, utilisations 

La fonction nextval() permet d'obtenir le numéro de séquence suivant. Son comportement n'est pas transactionnel. Une fois qu'un numéro est consommé, il n'est pas possible de revenir dessus, malgré un ROLLBACK de la transaction. La séquence est le seul objet à avoir un comportement de ce type.  

La fonction currval() permet d'obtenir le numéro de séquence courant, mais son usage nécessite d'avoir utilisé nextval() dans la session.  

Il est possible d'interroger une séquence avec une requête SELECT. Cela permet d'obtenir des informations sur la séquence, dont la dernière valeur utilisée dans la colonne last_value. Cet usage n'est pas recommandé en production et doit plutôt être utilisé à tire informatif.  

Exemples :  
Utilisation d'une séquence simple : 
``` 
CREATE SEQUENCE testseq
INCREMENT BY 1 MINVALUE 10 MAXVALUE 20 START WITH 15 CACHE 1;

SELECT currval('testseq');
ERROR: currval of sequence "testseq" is not yet defined in this session

SELECT * FROM testseq ;
- [ RECORD 1 ]-+--------
sequence_name | testseq
last_value | 15
start_value | 15
increment_by | 1
max_value | 20
min_value | 10
cache_value | 5
log_cnt | 0
is_cycled | f
is_called | f

SELECT nextval('testseq');
nextval
---------
15
(1 row)

SELECT currval('testseq');
currval
---------
15

SELECT nextval('testseq');
nextval
---------
16
(1 row)

ALTER SEQUENCE testseq RESTART WITH 5;
ERROR: RESTART value (5) cannot be less than MINVALUE(10)

DROP SEQUENCE testseq;
```

Utilisation d'une séquence simple avec cache :  
```
CREATE SEQUENCE testseq INCREMENT BY 1 CACHE 10;

SELECT nextval('testseq');
nextval
---------
1
```

Déconnexion et reconnexion de l'utilisateur : 
```
SELECT nextval('testseq');
nextval
---------
11
```
Suppression en cascade d'une séquence :  
```
CREATE TABLE t2 (id serial);
\d t2
Table "s2.t2"
Column | Type | Modifiers
--------+---------+-------------------------------------------------
id | integer | not null default nextval('t2_id_seq'::regclass)
DROP SEQUENCE t2_id_seq;
ERROR: cannot drop sequence t2_id_seq because other objects depend on it
DETAIL: default for table t2 column id depends on sequence t2_id_seq
HINT: Use DROP ... CASCADE to drop the dependent objects too.
DROP SEQUENCE t2_id_seq CASCADE;
NOTICE: drop cascades to default for table t2 column id
\d t2
Table "s2.t2"
Column | Type | Modifiers
--------+---------+-----------
id | integer | not null
```
