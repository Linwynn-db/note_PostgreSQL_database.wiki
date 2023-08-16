## Maintenance : VACUUM & VACUUM FULL  

**VACUUM Manuel Simple :**   
 
La commande VACUUM permet de récupérer l’espace utilisé par ces lignes afin d’éviter un accroissement continuel du volume occupé sur le disque. (recyclage), parce que :  
PostgreSQL ne supprime pas des tables les versions périmées des lignes après un UPDATE ou un DELETE, elles deviennent juste invisibles.  

`VACUUM nomdematable` ;  
marque les données expirées dans les tables et les index pour une utilisation future. Il ne tente pas de rendre au système de fichiers l’espace utilisé par les données obsolètes, sauf si l’espace est à la fin de la table et qu’un verrou exclusif de table peut être facilement obtenu.  
L’espace inutilisé au début ou au milieu du fichier ne provoque pas un raccourcissement du fichier et ne redonne pas d’espace mémoire au système d’exploitation. De même, l’espace d’une colonne supprimée n’est pas rendu.  

L'espace libéré n’est pas perdu : il sera disponible pour les prochaines lignes insérées et mises à jour, et la table n’aura pas besoin de grandir.  

Un VACUUM peut être lancé sans aucune gêne pour les utilisateurs. Il va juste générer des écritures supplémentaires.  

L’autovacuum s’occupe de tout cela en tâche de fond et de manière non intrusive, mais il arrive encore que l’on lance un VACUUM manuellement. 

option Verbose :  
``VACUUM VERBOSE livraisons``  
```
INFO: vacuuming "public.livraisons"
INFO: "livraisons": removed 100000 row versions in 541 pages
INFO: "livraisons": found 100000 removable, 300316 nonremovable
DALIBO Formations
row versions in 2165 out of 5406 pages
DÉTAIL : 0 dead row versions cannot be removed yet, oldest xmin: 6249883
There were 174 unused item pointers.
Skipped 0 pages due to buffer pins, 540 frozen pages.
0 pages are entirely empty.
CPU: user: 0.04 s, system: 0.00 s, elapsed: 0.08 s.
VACUUM
Temps : 88,990 ms
```
La vue ``pg_stat_progress_vacuum`` permet de suivre un VACUUM simple pendant son déroulement.  
maître ``log_autovacuum_min_duration`` à un niveau bas, ou 0  
L’outil vacuumdb permet d’exécuter depuis le shell un VACUUM sur une ou toutes les bases. Elle permet également d’exécuter des VACUUM sur plusieurs tables en parallèle  

Un VACUUM simple fait rarement gagner de l’espace disque.  

**VACUUM FULL**  
VACUMM FULL Permet de gagner plus de place sur l'espace disque comparer au VACUUM, c'est le cas car il réécrit les table et supprimer les lignes périméee ou les colonnes supprimées contrairement à VACUUM cela permet effectiviment de gagner leur espace sur les disques.
``VACUUM FULL nomdelatable``  

**Important**,  
personne ne peut écrire ni lire les donnée pendant l'opération, toute les session pour accéder aux tables sont mises en attente. 
Problème pouvant être rencontrer :  le VACUUM FULL peut lui‑même attendre la libération d’un verrou, tout en bloquant les transactions suivantes (phénomène
d’empilement des verrous).  
Pour éviter il est recommander de réaliser le FULL VACUUM de cette manière :  
```
ET lock_timout TO '3s';
VACUUM (FULL, VERBOSE) nomtable ;
```
Ainsi il y a annulation si le verrou ne c'est pas dégager avant 3 seconde.

**Important**,  
VACUUM FULL écrit la nouvelle version de la table à côté de l’ancienne version avant d’effacer cette dernière : l’espace occupé peut donc temporairement doubler. Si vos disques sont presque pleins, vous ne pourrez donc pas faire un VACUUM FULL d’une grosse table pour récupérer de l’espace !  

L’autovacuum ne procédera jamais à un VACUUM FULL, vous devrez toujours le demander explicitement. On le réservera aux périodes de maintenance, dans les cas où il est vraiment nécessaire.  

En effet, il ne sert à rien de chercher à réduire au strict minimum la taille des tables par des VACUUM FULL répétés. Dans une base active, les espaces libres sont vite réutilisés par de nouvelles données. Le bloat (l’espace inutilisé d’une table) se stabilise généralement dans une proportion dépendant des débits d’insertions, suppressions et modifications dans la table.

La vue pg_stat_progress_cluster permet de suivre un VACUUM FULL (à partir de PostgreSQL 12)
> Les VACUUM FULL ne sont pas tracés dans la vue pg_stat_user_tables

pour l'outil vacuumdb : vacuumdb --full  

**Utilisation de VACUUM sur une table pour : **  
- le nettoyage régulier;  
- entre les monter en version des batch  
- pendant que la base postgre tourne  

**Utilisation de VACUUM FULL pour :**  
- Après la suppression massif de données  
- si le verrou exclusif ne gêne pas la prod.
- maintenance exceptionnelle.

Note :  
Des VACUUM standards et une fréquence modérée sont une meilleure approche que des VACUUM FULL, même non fréquents.

Note :  
pour maintenir des tables mises à jour fréquemment : faites confiance à l’autovacuum jusque preuve du contraire  

Note :  
Les deux outils peuvent se lancer à la suite. Après un VACUUM FULL (bloquant) sur une table, on lance souvent immédiatement un VACUUM ANALYZE. Cela semble inutile du point de vue des données, mais les autres opérations de maintenance impliquées peuvent améliorer les performances.  

Note :  
VACUUM FULL est recommandé dans les cas où vous savez que vous avez supprimé ou modifié une grande partie des lignes d’une table, et que les espaces libres ne seront pas à nouveau remplis assez vite, de façon à ce que la taille de la table soit réduite de façon conséquente.  

## Maitenance : autovacuum  
L’autovacuum est activé par défaut, et il est conseillé de le laisser ainsi. Son paramétrage permet d’aller assez loin si nécessaire selon la taille et l’activité des tables.  
## Maintenance : ANALYSE  
## Maintenance : REINDEX   
## Maintenance : CLUSTER  
