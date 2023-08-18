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

Quelque note :
```
SELECT count(*)
FROM clients cl
JOIN contacts cn ON (cl.contact_id = cn.contact_id)
JOIN pays p ON (cn.code_pays = p.code_pays)
WHERE p.nom_pays IN ('FRANCE', 'ALLEMAGNE');
```

```
La syntaxe normalisée SQL impose d’écrire la requête de la façon suivante. La stabilité du résultat de
la requête est garantie par un tri explicite, s’il n’est pas précisé, la base de données va retourner les
lignes dans l’ordre physique qui est susceptible de changer entre deux exécutions :
SELECT numero_commande, nom AS nom_client
FROM commandes cm, clients cl, contacts cn
WHERE cm.client_id = cl.client_id
AND cl.contact_id = cn.contact_id
ORDER BY numero_commande
FETCH FIRST 20 ROWS ONLY
OFFSET 20;
```

Pour chaque pays, afficher une chaîne de caractères composée de son nom, suivi entre parenthèses de son code puis, séparé par une virgule, du nom de la région dont il fait partie.
```
SELECT nom_pays || ' (' || code_pays || '), ' || nom_region
FROM regions r
JOIN pays p ON (r.region_id = p.region_id);
```

```
SELECT cl.client_id, nom, telephone, nom_pays
FROM clients cl
JOIN commandes cm
USING (client_id)
JOIN contacts co
USING (contact_id)
JOIN pays p
USING (code_pays)
WHERE date_commande BETWEEN '2011-01-01' AND '2011-01-31';
```

```
SELECT numero_commande, date_commande, now() - date_commande AS age
FROM commandes
WHERE date_commande BETWEEN '2011-01-01' AND '2011-12-31'
ORDER BY date_commande
LIMIT 10;
```