```
-- Donne parmi tout les fuseaux horaires, celui de 'Greenwich'
SELECT * FROM pg_timezone_names WHERE name LIKE 'Greenwich';
   name    | abbrev | utc_offset | is_dst 
-----------+--------+------------+--------
 Greenwich | GMT    | 00:00:00   | f
(1 row)

-- Pour la session, change le fuseau horaire à "Greenwich"
SET TIME ZONE "GMT" ;
SET

-- Sélection du temps actuel
SELECT now() ;
2025-02-12 15:47:33.25865+00

-- Sélection le temps actuel + 1 mois et 1 jour
SELECT now() + INTERVAL '1 month 1 day' ;
?column?            
-------------------------------
 2025-03-13 16:07:25.593098+00
```
Ajouter 1 au nombre de type réel ‘1.42’. Pourquoi ce résultat ? Quel type de données permet
d’obtenir un résultat correct ?
```
SELECT REAL '1.42' + 1 AS resultat;
resultat
------------------
2.41999995708466
```

```
SELECT * FROM pays ORDER BY nom_pays ASC ;
```

```
SELECT * FROM pays WHERE nom_pays LIKE '%A%' OR nom_pays LIKE '%a%';
```
```
SELECT count(numero_ligne_commande) FROM lignes_commandes WHERE quantite BETWEEN 5 AND < 10 ;
 count 
-------
 54160
(1 row)
```