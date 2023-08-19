### La Création :
Pour créer un objet, il faut être propriétaire du schéma ou de la base auquel appartiendra l’objet ou
avoir le droit CREATE sur le schéma ou la base
La création d'objet passe par CREATE :
```
REATE SCHEMA s1;
CREATE TABLE t1 (c1 integer, c2 text);
CREATE SEQUENCE s1 INCREMENT BY 5 START 10;
```

### Modification : 
Modifier un objet veut dire modifier ses propriétés. On utilise dans ce cas l’ordre ALTER. Il faut être propriétaire de l’objet pour pouvoir le faire.
Deux propriétés sont communes à tous les objets : le nom de l’objet et son propriétaire. Deux autres sont fréquentes et dépendent du type de l’objet : le schéma et le tablespace. Les autres propriétés dépendent directement du type de l’objet.

```
ALTER type_objet ancien_nom RENAME TO nouveau_nom ;
-- Rename
ALTER type_objet nom_objet OWNER TO proprietaire ;
-- Changement de propiétaire sur l'objet
ALTER type_objet nom_objet SET SCHEMA nom_schema ;
-- changement de Schemas
```

### Supprimer un objet :  

Seul un propriétaire peut supprimer un objet. on utilise DROP. CASCADEpermet de tout supprimer d'un coup (avec les dépendances), pratique et dangereux.
```
DROP type_objet nom_objet ;
-- supression d'un objet
DROP type_objet nom_objet CASCADE ;
-- suppression d'un objet est de ces dépendances
```

### Les Schémas

Le système de Schémas et similaire en fonctionnement à l'espace de nommage `pg_namespace` en programmation, permet de répartir les objets de façon logique, il facilite aussi la gestion des droits (permet de révoquer le droit d'utilisation d'un schéma à un utilisateur pour que les objets contenus dans ce schéma ne soient plus accessibles à cet utilisateur).

Un schéma `public ` (< postgreSQL 15) est créé par défaut dans toute nouvelle base de données. Tout le monde a le droit d'y créer des objets. Il est cependant possible de révoquer ce droit ou supprimer ce schéma.  

```
Création d’un schéma reference :
CREATE SCHEMA reference;
Une table peut être créée dans ce schéma :
CREATE TABLE reference.communes (
commune text,
codepostal char(5),
departement text,
codeinsee integer
);
La suppression directe du schéma ne fonctionne pas car il porte encore la table communes :
DROP SCHEMA reference;
ERROR: cannot drop schema reference because other objects depend on it
DETAIL: table reference.communes depends on schema reference
HINT: Use DROP ... CASCADE to drop the dependent objects too.
L’option CASCADE permet de supprimer le schéma et ses objets dépendants :
DROP SCHEMA reference CASCADE;
NOTICE: drop cascades to table reference.communes
```