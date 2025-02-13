# Syntaxe :
```
SELECT expressions_colonnes
[ FROM elements_from ]
[ WHERE predicats ]
[ ORDER BY expressions_orderby ]
[ LIMIT limite ]
[ OFFSET offset ];
```
deux methode : 
```
SELECT appellation.libelle
FROM appellation;
```
Comme il n’y a pas d’ambiguïté avec la colonne libelle , la référence de la colonne 
appellation.libelle peut être simplifiée en libelle :
```
SELECT libelle
FROM appellation;
```
### plusieurs colonnes : 
```
SELECT id, libelle, region_id
FROM appellation;
```
### tuple entier : 
```
SELECT appellation
FROM appellation;
```
### Alias : 
```
SELECT 1 + 1 AS somme;
```
### dédoublement du résultat :  
💀 Il faut néanmoins faire attention à l’utilisation systématique de la clause DISTINCT . En effet, elle entraîne une déduplication systématique des données juste avant de retourner les résultats de la requête, ce qui va souvent consommer de la ressource mémoire, voire de la ressource disque si le volume de données à trier est important. De plus, cela va augmenter le temps de réponse de la requête du fait de cette opération supplémentaire.  
En règle générale, la clause DISTINCT devient inutile lorsqu’elle doit trier un ensemble qui contient des colonnes qui sont déjà uniques. Si une requête récupère une clé primaire, les données sont uniques par définition. Le SELECT DISTINCT sera alors transformé en simple SELECT .
```
SELECT DISTINCT expressions_colonnes
```
### Faire une opération arithmétique (+-/*) : 
```
SELECT SUM(contenance * nombre) FROM stock AS s ;
```
### Concaténation :  
☠️ De manière générale, il n’est pas recommandé de réaliser les opérations de formatage des données dans la base de données. La base de données ne doit servir qu’à récupérer les résultats, le formatage étant assuré par l’application.  
Différentes fonctions sont également applicables aux chaînes de caractères, de même qu’aux autres
types de données
```
SELECT SUM(contenance * nombre) || ' litres' FROM stock AS s ;
```
