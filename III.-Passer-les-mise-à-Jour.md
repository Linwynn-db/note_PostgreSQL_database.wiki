## Mise à jour mineure :  

– arrêter PostgreSQL  
– mettre à jour les binaires  
– redémarrer PostgreSQL  
– Pas besoin de s’occuper des données, sauf cas exceptionnel  
– bien lire les Release Notes pour s’en assurer  

1. Lire la Release Notes
2. Effectuer la mise à jour avec ``apt`` (Debian fait lui même l’arrêt et le redémarrage pour la mise à jour)

## Mise à jour majeur :  

– Bien lire les Release Notes  
– Bien tester l’application avec la nouvelle version  
– rechercher les régressions en terme de fonctionnalités et de performances  
– penser aux extensions et aux outils    

– Pour mettre à jour  
– mise à jour des binaires  
– et mise à jour/traitement des fichiers de données  

– 3 méthodes  
– dump/restore  
– réplication logique, externe (Slony) ou interne  
– `pg_upgrade` 

### methode dump/restore :  
- methode la moins risquer  
- methode la plus longue, d'autant plus si le volume de données est important  
- methode historique  

Cette méthode convient si le volume est inférieur à 100 Go ou si les autre méthode ne sont pas possible  
commande ``pg_dump`` puis ``pg_restore``  
pour augmenter la vitesse utiliser l'option jobs sur `pg_restore` qui est la partie lente, pour cela il faut avoir fait un `pg_dump -Fd` ou `pg_dump-Fc` 

### Mise à jour majeur par Slony  
Cela est personnellement la façon de faire que je trouve la plus pertinente, il y a une garantie de pouvoir retourner vers l'ancienne version sans perdre de données.  

La technique est la suivante :  
- Crée un doublon du serveur postgreSQL, ou alors installer la nouvelle version de postgreSQL sans toucher à l'ancienne version, sur le serveur.  
- Installer Slony sur l'ancienne et la nouvelle instance, et déclarer la réplication de l'ancienne instance vers la nouvelle. Les utilisateurs/dev peuvent continuer à travailler sur la base sur le temps du transfert/ synchronization, avec tous de même une perte de performance du au processus de fond.  
- Une fois la phase de synchronization terminer, la commande `switchover` pour rediriger les flux vers la nouvelle version de postgreSQL  
- en cas de problème refaire un `switchover` sur l'ancienne version  
- Une fois que la nouvelle version à était validé comme fonctionnel, désinstaller Slony sur les deux serveurs  
- Désinstaller l'ancien serveur.  

### Mise à jour majeur par réplication logique 
