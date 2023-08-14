### Fiabilité : journaux de transactions  
– Write Ahead Logs (WAL)  
– Chaque donnée est écrite 2 fois sur le disque !  
– Sécurité quasiment infaillible  
– Avantages :
1. WAL : écriture séquentielle  
2. un seul sync sur le WAL
3. fichiers de données : en asynchrone  
4. sauvegarde PITR et de la réplication fiables  

Les journaux de transactions (appelés souvent WAL, autrefois XLOG) sont une garantie contre les
pertes de données.  
Il s’agit d’une technique standard de journalisation appliquée à toutes les transactions. Ainsi lors
d’une modification de donnée, l’écriture au niveau du disque se fait en deux temps :  
– écriture immédiate dans le journal de transactions ;  
– écriture dans le fichier de données, plus tard, lors du prochain checkpoint.  

Ainsi en cas de crash :  
– PostgreSQL redémarre ;  
– PostgreSQL vérifie s’il reste des données non intégrées aux fichiers de données dans les jour‑
naux (mode recovery) ;  
– si c’est le cas, ces données sont recopiées dans les fichiers de données afin de retrouver un état
stable et cohérent.  

b Plus d’informations, lire cet article1.
Les écritures dans le journal se font de façon séquentielle, donc sans grand déplacement de la tête
d’écriture (sur un disque dur classique, c’est l’opération la plus coûteuse).
De plus, comme nous n’écrivons que dans un seul fichier de transactions, la synchronisation sur
disque peut se faire sur ce seul fichier, si le système de fichiers le supporte.  

L’écriture définitive dans les fichiers de données, asynchrone et généralement de manière lissée, per‑
met là aussi de gagner du temps.  

Mais les performances ne sont pas la seule raison des journaux de transactions. Ces journaux ont aussi
permis l’apparition de nouvelles fonctionnalités très intéressantes, comme le PITR et la réplication
physique, basés sur le rejeu des informations stockées dans ces journaux.

***
### Sauvegardes :  
> * Sauvegarde des fichiers à froid  
> > * outils système  

> * Import/Export logique  
> > * pg_dump, pg_dumpall, pg_restore  
> * Sauvegarde physique à chaud  
> > * pg_basebackup  
> > * sauvegarde PITR  

PostgreSQL supporte différentes solutions pour la sauvegarde.  

La plus simple revient à sauvegarder à froid tous les fichiers des différents répertoires de données
mais cela nécessite d’arrêter le serveur, ce qui occasionne une mise hors production plus ou moins
longue, suivant la volumétrie à sauvegarder.  

L’export logique se fait avec le serveur démarré. Plusieurs outils sont proposés : pg_dump pour sau‑
vegarder une base, pg_dumpall pour sauvegarder toutes les bases. Suivant le format de l’export,
l’import se fera avec les outils psql ou pg_restore. Les sauvegardes se font à chaud et sont cohé‑
rentes sans blocage de l’activité (seuls la suppression des tables et le changement de leur définition
sont interdits).  
Enfin, il est possible de sauvegarder les fichiers à chaud. Cela nécessite de mettre en place l’archivage
des journaux de transactions. L’outil pg_basebackup est conseillé pour ce type de sauvegarde.
Il est à noter qu’il existe un grand nombre d’outils développés par la communauté pour faciliter en‑
core plus la gestion des sauvegardes avec des fonctionnalités avancées comme le PITR (Point In Time Recovery) ou la gestion de la rétention, notamment pg_back (sauvegarde logique), pgBackRest ou barman (sauvegarde physique).