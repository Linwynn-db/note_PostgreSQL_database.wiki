### Sécurité
- Initialiser le mots de passes système postgres : ``passwd postgres`` 
> parfois pas fait automatiquement  

Pour éviter les attaque future sur l'utilisateur postgres, il faudras enlever la définission du mots de passe pour postgres et faire les connexions via SSH.  
lien : https://blog.sucuri.net/2013/07/ssh-brute-force-the-10-year-old-attack-that-still-persists.html, l'attaque Brut Force utilisateur postgres est dans le top 10.  
Donc pour la configuration mimnima sécurité, utilisation de l'authentification _peer_ pour les rôles postgres.  

La création du SuperUtilisateur doit éviter **admin**, **root**

## Configuration du moteur (``postgresql.conf``)
### Outils d'aide à la configuration :  
> Création automatique de configuration  
> > – pgtune et https://pgtune.leopard.in.ua/  
> > – http://pgconfigurator.cybertec.at/  

> – Documentation et analyse de configuration  
> > – https://postgresqlco.nf  
### accès au serveur :   
```
conf par defaut : 
listen_addresses = '*'
port = 5432
password_encryption = scram-sha-256
```
remplacer le paramètre de ``listen_adresses`` par ``= 'localhost, X.X.X.X # ou x.X.X.X est le(s) interface(s) destinées à être utiliser, meilleurs pratique que '*'``
Aucun intêret de changer le port 5432. excepter :  
> si vous voulez exécuter plusieurs instances PostgreSQL sur le même serveur (physique ou virtuel). En effet, plusieurs instances sur une même machine ne peuvent pas écouter  

> Une instance PostgreSQL n’écoute jamais que sur ce seul port, et tous les clients se connectent dessus.
Il n’existe pas de notion de listener ou d’outil de redirection comme sur d’autres bases de données concurrentes, du moins sans outil supplémentaire (par exemple le pooler pgBouncer).  

> S’il y a plusieurs instances dans une même machine, elles devront posséder chacune un couple adresse IP/port unique. En pratique, il vaut mieux attribuer un port par instance. Bien sûr, PostgreSQL refusera de démarrer s’il voit que le port est déjà occupé. sur le même couple adresse IP et port.

pour version postgreSQL < 10 passer `password_encryption` à md5

### Configuration du nombre de connexions
``max_connections`` paramètre du max. de connexion val. def. 100  
``superuser_reserved_connections`` réserve quelques connexions au superutilisateur
Note :  
> Il peut être intéressant de le diminuer pour interdire d’avoir trop de connexions actives. Cela permet
de soulager les entrées‑sorties, ou de monter work_mem (la mémoire de tri). À l’inverse, il est possible
d’augmenter max_connections pour qu’un plus grand nombre d’utilisateurs ou d’applications
puisse se connecter en même temps.  

> Au niveau mémoire, un processus consomme par défaut 2 Mo de mémoire vive. Cette consommation
peut augmenter suivant son activité.  

> Il faut surtout savoir qu’à chaque connexion se voit associée un processus sur le serveur, processus
qui n’est vraiment actif qu’à l’exécution d’une requête. Il s’agit donc d’arbitrer entre :  
– le nombre de requêtes à exécuter à un instant T ;  
– le nombre de CPU disponibles ;  
– la complexité et la longueur des requêtes ;  
– et même le nombre de processus que peut gérer l’OS.  

> Il ne sert à rien d’autoriser des milliers de connexions s’il n’y a que quelques processeurs, ou si les re‑
quêtes sont lourdes. Si le nombre de requêtes réellement actives augmente fortement, le serveur peut
s’effondrer. Restreindre les connexions permet de préserver le serveur, même si certaines connexions
sont refusées.  

> même si une connexion inactive ne consomme pas de CPU et peu de RAM, elle a tout de même
un impact. En effet, une connexion active va générer assez fréquemment ce qu’on appelle un snapshot
(ou une image) de l’état des transactions de la base. La durée de création de ce snapshot dépend
principalement du nombre de connexions, actives ou non, sur le serveur. Donc une connexion active
consommera plus de CPU s’il y a 399 autres connexions, actives ou non, que s’il y a 9 connexions,
actives ou non. Ce comportement est partiellement corrigé avec la version 14. Mais il vaut mieux éviter
d’avoir des milliers de connexions ouvertes « au cas où ».  

> Intercaler un « pooler » comme pgBouncer entre les clients et l’instance peut se justifier dans certains
cas :  
– connexions/déconnexions très fréquentes ;  
– centaines, voire milliers, de connexions généralement inactives ;  
– limitation du nombre de connexions actives avec mise en attente au niveau du pooler (sans erreur).

### Configuration de la mémoire partagée :  

fonctionnement : 
> chaque fois que PostgreSQL a besoin de lire ou d’écrire des données, il les charge d’abord dans son cache interne. Ce cache ne sert qu’à ça : stocker des blocs disques qui sont accessibles à tous les processus PostgreSQL, ce qui permet d’éviter de trop fréquents accès disques car ces accès sont lents. La taille de ce cache dépend d’un paramètre appelé shared_buffers.

> Pour dimensionner shared_buffers sur un serveur dédié à PostgreSQL, la documentation officielle donne 25 % de la mémoire vive totale comme un bon point de départ et déconseille de dépasser 40 %, car le cache du système d’exploitation est aussi utilisé.  

Pour 32 Go, ``shared_buffers = 8GB``  
nécessite redémarrage de l'instance

> Attention : une valeur élevée de shared_buffers (au‑delà de 8 Go) nécessite de paramétrer finement le système d’exploitation (Huge Pages notamment) et d’autres paramètres comme max_wal_size, et de s’assurer qu’il restera de la mémoire pour le reste des opérations (tri…)  

> Le défaut de 128 Mo n’est donc pas adapté à un serveur sur une machine récente.  

> À cause du coût de la gestion de cette mémoire, surtout avec de nombreux processeurs ou de nombreux clients, une règle conservatrice peut être de ne pas dépasser 8 ou 10 Go, surtout sur les versions les moins récentes de PostgreSQL. Jusqu’en 9.6, sous Windows, il était même conseillé de ne pas dépasser 512 Mo.

### Configuration : mémoire des processus  
> Les processus de PostgreSQL ont accès à la mémoire partagée, définie principalement par shared_buffers, mais ils ont aussi leur mémoire propre. Cette mémoire n’est utilisable que par le processus l’ayant allouée.  

> Le paramètre le plus important est work_mem, qui définit la taille de la mémoire de travail d’un processus lors d’une requête, principalement lors d’opérations de tri : ORDER BY, certaines jointures, déduplication… Autre paramètre capital, maintenance_work_mem est la mémoire pour les opé‑
rations de maintenance lourdes : VACUUM, CREATE INDEX, ajouts de clé étrangère…  

> Cette mémoire est rendue immédiatement après la fin de l’ordre concerné.  

``maintenance_work_mem`` 256 Mo à 1 Go machine recentes, monter au dessus est rare mais peut être pertinent pour les très gros index

Pour ``work_mem``, c’est beaucoup plus compliqué.  
_**Concentration de lecture nécessaire**_  

**Trop bas :**  
Si work_mem est trop bas, beaucoup d’opérations de tri, y compris nombre de jointures, ne s’effectueront pas en RAM. Par exemple, si une jointure par hachage impose d’utiliser 100 Mo en mémoire, mais que work_mem vaut 10 Mo, PostgreSQL écrira des dizaines de Mo sur disque à chaque appel de la jointure. Si, par contre, le paramètre work_mem vaut 60 Mo, aucune écriture n’aura lieu
sur disque, ce qui accélérera forcément la requête.  

Trop de fichiers temporaires peuvent ralentir les opérations, voire saturer le disque. Un work_mem
trop bas peut aussi contraindre le planificateur à choisir des plans d’exécution moins optimaux.

**Trop Haut :**  
Par contre, si work_mem est trop haut, et que trop de requêtes le consomment simultanément, le danger est de saturer la RAM. Il n’existe en effet pas de limite à la consommation des sessions de PostgreSQL, ni globalement ni par session !  
Or l’overcommit n’est pas paramétré sous Linux par défaut : la première conséquence de la saturation est l’assèchement du cache système (complémentaire de celui de PostgreSQL), et la dégradation des performances. Puis le système va se mettre à swapper, avec à la clé un ralentissement général et durable. Enfin le noyau, à court de mémoire, peut être amené à tuer un processus de PostgreSQL. Cela mène à l’arrêt de l’instance, ou plus fréquemment à son redémarrage brutal avec coupure de toutes les connexions et requêtes en cours.

Suivant la complexité des requêtes, il est possible qu’un processus utilise plusieurs fois work_mem
(par exemple si une requête fait une jointure et un tri, ou qu’un nœud est parallélisé). À l’inverse, beaucoup de requêtes ne nécessitent aucune mémoire de travail.  

La valeur de work_mem dépend donc beaucoup de la mémoire disponible, des requêtes et du nombre de connexions actives.  

Si le nombre de requêtes simultanées est important, work_mem devra être faible. Avec peu de requêtes simultanées, work_mem pourra être augmenté sans risque.

Il n’y a pas de formule de calcul miracle. Une première estimation courante, bien que très conservatrice, peut être :  
``work_mem = mémoire / max_connections``  
On obtient alors, sur un serveur dédié avec 16 Go de RAM et 200 connexions autorisées :
``work_mem = 80MB``  

paramétrage plus fin proposer disponible ici : https://thebuild.com/blog/2023/03/13/everything-you-know-about-setting-work_mem-is-wrong/  
``work_mem = 4 × mémoire libre / max_connections``
Soit, pour une machine dédiée avec 16 Go de RAM, donc 4 Go de shared buffers, et 200 connections :
``work_mem = 240MB``  

Dans l’idéal, si l’on a le temps pour une étude, on montera work_mem jusqu’à voir disparaître l’essentiel des fichiers temporaires dans les traces, tout en restant loin de saturer la RAM lors des pics de charge. **[ à faire sur mon banc de test ]**  

hash_mem_multiplier :  
> À partir de PostgreSQL 13, un paramètre multiplicateur peut s’appliquer à certaines opérations particulières (le hachage, lors de jointures ou agrégations). Nommé `hash_mem_multiplier`, il vaut 1
par défaut en versions 13 et 14, et 2 à partir de la 15. `hash_mem_multiplier` permet de donner plus de RAM à ces opérations sans augmenter globalement `work_mem`. 

> Il existe d’autres paramètres influant sur les besoins en mémoires, moins importants pour une première approche.

### Configuration des journaux de transactions  
> À chaque fois qu’une transaction est validée (COMMIT), PostgreSQL écrit les modifications qu’elle a générées dans les journaux de transaction  

> Afin de garantir la durabilité, PostgreSQL effectue des écritures synchrones des journaux de transaction, donc une écriture physique des données sur le disque. Cela a un coût important sur les performances en écritures s’il y a de nombreuses transactions mais c’est le prix de la sécurité.  

Le paramètre `fsync` permet de désactiver l’envoi de l’ordre de synchronisation au système d’exploitation. Ce paramètre **doit rester activer en production**. Dans le cas contraire, un arrêt brutal de la machine peut mener à la perte des journaux non encore enregistrés et à la corruption de l’instance.  
D’autres paramètres et techniques existent pour gagner en performance (et notamment si certaines données peuvent être perdues) sans pour autant risquer de corrompre l’instance.

### Précision sur les journaux de transactions :  
![image](https://github.com/Linwynn-db/note_PostgreSQL_database/assets/142123422/954e1b45-4418-4a3b-af2e-9b69fa9aeae6)  

Explication Synchrone / asynchrone [A retenir] :  
Une écriture peut être soit synchrone soit asynchrone. Pour comprendre ce mécanisme, nous allons simplifier le cheminement de l’écriture d’un bloc :  

– Dans le cas d’une écriture asynchrone : Un processus qui modifie un fichier écrit en fait d’abord dans le cache du système de fichiers du système d’exploitation (OS), cache situé en RAM (mémoire volatile). L’OS confirme tout de suite au processus que l’écriture a été réalisée pour lui rendre la main au plus vite : il y a donc un gain en performance important. Cependant, le bloc ne sera écrit sur disque que plus tard afin notamment de grouper les demandes d’écritures des autres processus, et de réduire les déplacements des têtes de lecture/écriture des disques, qui sont des opérations coûteuses en temps. Entre la confirmation de l’écriture et l’écriture réelle sur les disques, il peut se passer un certain délai : si une panne survient durant celui‑ci, les données soi‑disant écrites seront perdues, car pas encore physiquement sur le disque.  

– Dans le cas d’une écriture synchrone : Un processus écrit dans le cache du système d’exploitation, puis demande explicitement à l’OS d’effectuer la synchronisation (écriture physique) sur disque. Les blocs sont donc écrits sur les disques immédiatement et le processus n’a la confirmation de l’écriture qu’une fois cela fait. Il attendra donc pendant la durée de cette opération, mais il aura la garantie que la donnée est bien présente physiquement sur
les disques. Cette synchronisation est très coûteuse et lente (encore plus avec un disque dur classique et ses têtes de disques à déplacer).  

Un phénomène équivalent peut se produire à nouveau au niveau matériel (hors du contrôle de l’OS) : pour gagner en performance, les constructeurs ont rajouté un système de cache au sein des cartes RAID. L’OS (et donc le processus qui écrit) a donc confirmation de l’écriture dès que la donnée est présente dans ce cache, alors qu’elle n’est pas encore écrite sur disque. Afin d’éviter la perte de donnée en cas de panne électrique, ce cache est secouru par une batterie qui laissera le temps d’écrire le contenu du cache. Vérifiez qu’elle est bien présente sur vos disques et vos cartes contrôleur RAID. [lien : ]

### Configuration des traces 

PostgreSQL dispose de plusieurs moyens pour enregistrer les traces : 
soit il les envoie sur la sortie des erreurs (`stderr`, `csvlog` et `jsonlog`), soit il les envoie à `syslog`, (`eventlog` Windows). Dans le cas où les traces sont envoyées sur la sortie des erreurs, il peut récupérer les messages via un démon appelé `logger process` qui va enregistrer les messages dans des fichiers. Ce démon s’active en configurant le paramètre `logging_collector` mis en "on".  

Debian utilise `stderr` sans necesité de changer la configuration, c’est le système qui dépose les traces dans `/var/log/postgresql/postgresql-VERSION-nominstance.log`  

format de log recommander par pgBadger :  
`log_line_prefix = '%t [%p]: [%l-1] db=%d,user=%u,app=%a,client=%h '`  
`lc_messages = C`  (permet de setup les logs toujours en anglais)

### Configuration des tache de fond :  
laisser :  
`autovacuum = on`  
`track_counts = on` 

En dehors du `logger process`, PostgreSQL dispose d’autres tâches de fond.  

Les processus autovacuum jouent un rôle important pour disposer de bonnes performances : ils empêchent une fragmentation excessive des tables et index, et mettent à jour les statistiques sur les données (statistiques servant à l’optimiseur de requêtes).  

La récupération des statistiques sur l’activité permet le bon fonctionnement de l’autovacuum et donne de nombreuses informations importantes à l’administrateur de bases de données.  

Ces deux tâches de fond devraient toujours être activés. 

### configuration automatique :  
Pour rappel :  
– Création automatique de configuration  
– pgtune et https://pgtune.leopard.in.ua/  
– http://pgconfigurator.cybertec.at/  
– Documentation et analyse de configuration  
– https://postgresqlco.nf  