Object définis  par la norme SQL :  
* Schémas
* séquences
* tables
* contraintes
* domaines
* vues
* fonctions
* triggers

### Crée des objets
Ordre CREATE, syntaxe spécifique au type d'objet  
Pour crée un objet, il faut être propriétaire du schéma ou de la base auquel appartiendra l'objet ou avoir le droit CREATE sur le schéma ou la base.  
```
CREATE SCHEMA s1;
CREATE TABLE t1 (c1 integer, c2 text);
CREATE SEQUENCE s1 INCREMENT BY 5 START 10;
```
### Modifier des objets  
Ordre ALTER, syntaxe spécifique au type d'objet  
Modifier un objet veut dire modifier ses propriétés. Il faut être propriétaire de l'objet pour pouvoir le faire.  
Deux propriétés sont communes à tous les objets : le nom de l'objet et son propriétaire.  
Deux autres sont fréquentes et dépendent du type de l'objet : le schéma et la tablespace.  
Les autres propriétés dépendent directement du type de l'objet.  

renommage :  
```
ALTER type_objet_ancien_nom RENAME TO nouveau_nom ;
```
changement de propriétaire :  
```
ALTER type_objet nom_objet OWNER TO prorpietaire;
```
changement de schéma :  
```
ALTER type_objet nom_objet SET SCHEMA nom_schema;
```
### Supprimer des objets
Ordre DROP  
Seul un propriétaire peut supprimer un objet.  
Si un objet dépendant de l'objet à supprimer a luis aussi une dépendance, sa dépendance sera également supprimée. Ainsi de suite jusqu'à la dernière dépendance.    
L'ordre CASCADE est dangereux.
```
DROP type_objet nom_objet;  
```
supprimer un objet et ses dépendances :  
```
DROP type_objet nom_objet CASCADE;
```