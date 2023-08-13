### 1- Installation  
Sous Debian : ``apt-cache search postgresql-<version>`` ``apt-get install postgresql-xx`` 
Voir Section 1.2 
Les répertoire principaux :  
conf : ``/etc/postgresql/<version>/<cluster_pg>``  
> ``/etc/postgresql/<version>/<cluster_pg>/postgresql.conf`` _Fichier de configuraiton principal_  
 ``/etc/postgresql/<version>/<cluster_pg>/hba.conf`` _Fichier de configuration_  

data : ``/var/lib/posgresql/<cluster>/<cluster_pg>``

<html><body>
<!--StartFragment--><p class="title"><strong>Tableau 70.1. Contenu de <code class="varname">PGDATA</code></strong></p><div class="table-contents">

Élément | Description
-- | --
PG_VERSION | Un fichier contenant le numéro de version majeur de        PostgreSQL
base | Sous-répertoire contenant les sous-répertoires par base de        données
current_logfiles | Fichier contenant le ou les fichiers de trace en cours d'écriture        par le gestionnaire de traces.
global | Sous-répertoire contenant les tables communes au groupe, telles que        pg_database
pg_commit_ts | Sous-répertoire contenant des données d'horodatage des        validations de transactions
pg_dynshmem | Sous-répertoire contenant les fichiers utilisés par le système de gestion        de la mémoire partagée dynamique
pg_logical | Sous-répertoire contenant les données de statut pour le décodage logique
pg_multixact | Sous-répertoire contenant des données sur l'état des        multi-transactions (utilisé pour les verrous de lignes partagées)
pg_notify | Sous-répertoire contenant les données de statut de LISTEN/NOTIFY
pg_replslot | Sous-répertoire contenant les données des slots de réplication
pg_serial | Sous-répertoire contenant des informations sur les transactions        sérialisables validées
pg_snapshots | Sous-répertoire contenant les snapshots (images) exportés
pg_stat | Sous-répertoire contenant les fichiers permanents pour le sous-système de        statistiques
pg_stat_tmp | Sous-répertoire contenant les fichiers temporaires pour le sous-système        des statistiques
pg_subtrans | Sous-répertoire contenant les données d'états des        sous-transaction
pg_tblspc | Sous-répertoire contenant les liens symboliques vers les espaces        logiques
pg_twophase | Sous-répertoire contenant les fichiers d'état pour les transactions        préparées
pg_wal | Sous-répertoire contenant les fichiers WAL (Write Ahead Log)
pg_xact | Sous-répertoire contenant les données d'état de validation des        transactions
postgresql.auto.conf | Fichier utilisé pour les paramètres configurés avec la commande        ALTER SYSTEM
postmaster.opts | Un fichier enregistrant les options en ligne de commande avec        lesquelles le serveur a été lancé la dernière fois
postmaster.pid | Un fichier verrou contenant l'identifiant du processus postmaster en        cours d'exécution (PID), le chemin du répertoire de données, la date et        l'heure du lancement de postmaster, le numéro de port, le chemin du        répertoire du socket de domaine Unix (pourrait être vide), la première adresse        valide dans listen_address (adresse IP ou *, ou vide s'il        n'y a pas d'écoute TCP) et l'identifiant du segment de mémoire partagé (ce        fichier est supprimé à l'arrêt du serveur)

</div><!--EndFragment-->
</body>
</html>

***
### psql Syntax
> \h _Aide_  
\\? _Afficher toute les commande_  
\q _Sortir de psql_