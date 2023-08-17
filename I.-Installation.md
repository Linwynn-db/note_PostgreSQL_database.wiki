### 1- Installation  
Sous Debian :  
``apt-cache search postgresql-<version>`` ``apt-get install postgresql-<version-majeure>``  
``apt-get install postgresql-doc-<version majeure>``  

dalibo book : "il est recommandé d’installer également les bibliothèques de développement"   
``postgresql-server-dev-<version majeure>``  

Organisation des fichier :  
``/usr/lib/postgresql/<version majeure>/bin`` les binaires.  
``/var/lib/postgresql/<version majeure>/<nominstance>`` les données  
``etc/postgresql/<version majeure>/<nominstance>`` les fichier de conf, il y a en aussi dans le répertoire de données  
``var/log/postgresql/postgresql-<version majeure>-<nominstance>.log`` les logs généraux postgreSQL  
``/var/run/postgresql`` Voir les PID (process en cours de concernant postgreSQL)  

l'ajout des dépot ``/etc/apt/sources.list.d/pgdg.list`` :  
``deb http://apt.postgresql.org/pub/repos/apt/ buster-pgdg main`` > Adapter la commande au code de distrib. ``lsb_release -cs``  

récupération de la clé publique :  
``wget --quiet -O - http://apt.postgresql.org/pub/repos/apt/ACCC4CF8.asc \
| sudo apt-key add -``
``apt update ``
***

### psql Syntax
> \h _Aide_  
\\? _Afficher toute les commande_  
\q _Sortir de psql_