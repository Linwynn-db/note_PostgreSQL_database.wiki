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

