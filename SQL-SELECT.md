Sur ORDER BY :
```
ORDER BY 'chaine_de_carcactère' COLLATE DESC;
-- Trie sur les chaîne de caractère 
ORDER BY nombre NULLS FIRST ASC;
-- Trie avec les valeurs NULL en premier
ORDER BY nombre NULLS LAST DESC; 
-- Trie sur les valeurs NULL, mise en dernier
```
Limiter les résultats OFFSET, FETCH : 
``` 
OFFSET permet d'exlure les n premières lignes du résultat
FETCH permet de limiter au maximum n le nombre de lignes du résultat, La clause FIRST ou NEXT est obligatoire avec un FETCH  est n'a aucun impact
les deux peuvent être combiner, OFFSET est avant FETCH
SELECT * FROM generate_series(1, 10) FETCH FIRST 5 ROWS ONLY;
-- Affiche les 6 première ligne de la table
SELECT * FROM generate_series(1, 10) OFFSET 4;
-- Exclue les 4 première ligne de la table
SELECT * FROM generate_series(1, 10) OFFSET 4 LIMIT 2;
-- Affiche deux lignes excle les quatre premier resultat
```
temporel date, heure, intervalle de temps : 
```
date : date
heure : time
date et heure : timestamp
interval de temps: interval
```

***

type de donnée :  

`jsonb` pour le stockage de documents json, c'est un type qui permet de vérifier la structure du document en json, il a des fonctions de maniuplation spécifiques. https://docs.postgresql.fr/current/functions-json.html  

`xml` même concept. https://docs.postgresql.fr/current/functions-xml.html  

`hstore` stockage de document au format de type clé/valeu.  

`bytea` permet de stocker des objets binaires dans une table.  
`array` permet de stocker des tableaux   
`enum` permet des énumérations  
`range` permet de stocker des intervalles de données  

```
-- utilisation de enum
CREATE TYPE arc_en_ciel AS ENUM (
'red', 'orange', 'yellow', 'green', 'blue', 'purple'
);
CREATE TABLE test (id integer, couleur arc_en_ciel);
INSERT INTO test (id, couleur) VALUES (1, 'red');
INSERT INTO test (id, couleur) VALUES (2, 'pink');
ERROR: invalid input value for enum arc_en_ciel: "pink"
LINE 1: INSERT INTO test (id, couleur) VALUES (2, 'pink');
```