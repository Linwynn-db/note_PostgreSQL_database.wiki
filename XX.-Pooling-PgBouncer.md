# Fonctionnement général : 
PgBouncer est techniquement assez simple : il s’agit d’un simple démon, auxquelles les applicatifs se connectent (en croyant avoir affaire à PostgreSQL), et qui retransmet requêtes et données.  

PgBouncer dispose de nombreuses fonctionnalités, toutes liées au pooling de connexions. La majorité de ces fonctionnalités ne sont pas disponibles avec PgPool.  

Conseil 1 : PgBouncer n’offre pas de répartition de charge. Ses créateurs renvoient vers des outils au niveau TCP comme HAProxy.  
Conseil 2 : Pour les bascules d’un serveur à l’autre, ils conseillent plutôt de s’appuyer sur le niveau DNS.  

### Installation : 
apt install pgbounder
### fichier de configuration 
```/etc/pgbouncer/pgbouncer.ini.```
type : `parametre = valeur` toujours qu'une seul unités pour les valeurs

les sections : 
- `[databases]`, pour chaque bse on spécifie la chaîne de connexion à utiliser.
- `[users]`, pour les propriétés liées aux utilisateurs.
- `[pgbouncer]`, reste de la configuration
