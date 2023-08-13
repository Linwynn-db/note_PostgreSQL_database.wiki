### Les différentes clé :  

Primary Key, Candidate Key, SuperKey, alternate key, foreign key, surragate key, natural key, simple key, composite key, conpound key, intelligent key.  

- Unique identifier d'une table (ex : numéro SIRET d'une entreprise), **Primary Key**, valeur Null non permise, irreducticle (seul les éléments qu'il permet l'identification de l'unicité, et rien de plus).
- Le terme **Candidate Key** réfère à une colonne candidat pour la Primary Key, need Unique identifier no Null, of course !  
- Une Superkey est une Candidate Key + d'autre attribut (ex : {State_Code, Région} State_code est une Primary Key, Région est un attribut supplémentaire) utiliser pour la régression de Normal From (denormalisation).
- Alternate Key sert quand il y a plusieur Candidate Key, étant donner qu'une seul Entité Primary Key est possible dans une base, Alternate key permet de continuer d'assurer l'unicité d'autres clé sans les declarer en primary key [Commande SQL : UNIQUE(State_Name);] 
- Foreign Key permet de faire référence à une clé primaire d'une autre table (fait test de match de chaque item de la colonne foreign key avec la colonne primary key  
- Natural Key est un cas précis d'une Primary Key, elle précise que celle-ci en plus de permettre l'identification unique, est aussi reconnu dans les contexte humain ("FR" est une clé naturel, un numéro de sécurité social, une adresse mail, ISBN pour les livres, etc...)
- Surragate Key IS Primary Key WHERE Primary Key -> Foreign Key EXIST AND Primary Key IS NOT Natural Keyn quand on utilise une Surragate Key il faut pratiquement toujours l'associer à une alternate key.
- Composite Key est une combinaison de plusieurs attribut grouper dans une Primary Key
- Compound Key est une Composite Key de Foreign Key
![image](https://github.com/Linwynn-db/note_PostgreSQL_database/assets/142123422/e20c2629-c6d5-4c77-a8c1-04545b2e58a1)

- Simple Key designe une Primary Key qui ne contient qu'un seul attribut

- Intelligent Key est une Primary Key dont l'item permet plusieurs trie (typiquement un code, ex: CLS-TRN-016 permet d'identifier CLS pour une dénomination d'un produit classique, TRN, pour train, 016 pour numéro 16)