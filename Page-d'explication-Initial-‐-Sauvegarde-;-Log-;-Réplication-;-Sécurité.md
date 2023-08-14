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

L’export logique se fait avec le serveur démarré. **Plusieurs outils** sont proposés : `pg_dump` pour sau‑
vegarder une base, `pg_dumpall` pour sauvegarder toutes les bases. Suivant le format de l’export,
l’import se fera avec les outils psql ou `pg_restore`. Les sauvegardes se font à chaud et sont cohérentes sans blocage de l’activité (seuls la suppression des tables et le changement de leur définition
sont interdits).  
Enfin, il est possible de **sauvegarder les fichiers à chaud**. Cela nécessite de **mettre en place l’archivage des journaux de transactions**. L’outil `pg_basebackup` est conseillé pour ce type de sauvegarde.
Il est à noter qu’il existe un grand nombre d’outils développés par la communauté pour faciliter encore plus la gestion des sauvegardes avec des fonctionnalités avancées comme le PITR (Point In Time Recovery) ou la gestion de la rétention, notamment `pg_back `**(sauvegarde logique)**, `pgBackRest `ou `barman `**(sauvegarde physique)**.

***
### Réplication
> * Réplication physique  
> > * instance complète  
> > * même architecture  
> * Réplication logique (PG 10+)  
> > * table par table / colonne par colonne avec ou sans filtre (PG 15)  
> > * voire opération par opération  
> * Asynchrones ou synchrone  
> * Asymétriques  

PostgreSQL dispose de la réplication depuis de nombreuses années.  

Le **premier type** de réplication intégrée est la **réplication physique**. Il n’y a pas de granularité, c’est **forcément l’instance complète** (toutes les bases de données), et au niveau des fichiers de données. Cette réplication est **asymétrique**: **un seul serveur primaire effectue lectures comme écritures, et les serveurs secondaires n’acceptent que des lectures**.  

Le deuxième type de réplication est bien plus récent vu qu’il a été ajouté en version 10. Il s’agit d’une **réplication logique**, où **les données elles‑mêmes sont répliquées**. Cette réplication est elle aussi **asymétrique**. Cependant, ceci **se configure table par table** (et non pas au niveau de l’instance comme pour la réplication physique). Avec la **version 15**, il devient possible de **choisir quelles colonnes sont publiées et de filtre les lignes à publier**.  

La _réplication logique_ n’est pas intéressante quand nous voulons un serveur sur lequel **basculer en cas de problème sur le primaire**. Dans ce cas, il vaut mieux utiliser la **réplication physique**. Par contre, c’est le _bon _type de réplication pour une _réplication partielle_ ou pour une mise à jour de version majeure.  

Dans les deux cas, les modifications sont transmises en asynchrone (avec un délai possible). Il est cependant possible de la configurer en synchrone pour tous les serveurs ou seulement certains.  

***
### Sécurité
> * Fichier pg_hba.conf  
> * Filtrage IP  
> * Authentification interne (MD5, SCRAM‑SHA‑256)  
> * Authentification externe (identd, LDAP, Kerberos…)  
> * Support natif de SSL  

Le filtrage des connexions se paramètre dans le fichier de configuration pg_hba.conf. Nous pouvons y définir quels utilisateurs (déclarés auprès de PostgreSQL) peuvent se connecter à quelles bases, et depuis quelles adresses IP.  

L’authentification peut se baser sur des mots de passe chiffrés propres à PostgreSQL (md5 ou le plus récent et plus sécurisé scram-sha-256 en version 10), ou se baser sur une méthode externe (auprès de l’OS, ou notamment LDAP ou Kerberos qui couvre aussi Active Directory).  

L’authentification et le chiffrement de la connexion par SSL sont couverts.