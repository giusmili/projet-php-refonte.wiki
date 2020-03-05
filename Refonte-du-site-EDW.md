L'EDW (Ecole du web) vous confie la refonte de leur site web. Le client souhaite une refonte au niveau de la structuration des pages qui présentent des défauts au niveau accessibilité et SEO : un peu plus de visibilité dans les moteurs de recherche. 
Après une analyse sur **LightHouse** voici quels sont les résultats **SEO** et de performance:
1. Performance : 29%
2. Accessibilité : 90%
3. Best-practice : 83%
4. SEO : 64 %

Il faut analyser le code et voir de quelle manière on peut améliorer ces 4 points.
Le client souhaite également que le site soit accessible également sur tablette et smartphone ce qui n'est pas le cas aujourd’hui.
Pour cela vous devez modifier également la css. Pour le moment tout est géré en pixel et pour que tout soit plus souple il faudrait convertir tout en rem.
Après analyse au w3c il y a des erreurs de code que vous devez résoudre : en tout on comptabilise 4 erreurs.
Pour les templates il faut que le footer apparaisse dans toutes les pages ce qui n'est pas le cas et créer un répertoires pour les fichiers statiques se trouvant dans la partie **head**. Pour la navigation des pages qui se trouve dans le fichier d'index il faut créer un fichier d'inclusion et l'intégrer dynamiquement.

## Refonte formulaire de contact
Pour cette partie le client souhaite refonter le formulaire de contact et le replacer par celui qui existe déjà dans la page contact.html.
Pour cela vous avez une créa formulaire dans le répertoire **crea**.
Tous les fichier du répertoires template ont une extension .html il faudrat changer l'extension .php voir .inc.php pour mieux gérer les affichages dynamiques. 

## La BDD
Dans le répertoire bdd vous trouverez une base de donnée et table pour l'insertion des données inscriptions des étudiants qui est simplement structurée.
La base de donnée s'appelle ecole et la table eleve.sql. Pour cela il faut faire un simple import dans la partie mySQL admin.

## Conclusion
Cette partie de refonte prévoit également la création d'un back-office pour ajouter, modifier ou supprimer une inscription. Pour cela le client a décidé de le faire en dernière étape.
Le projet doit être stocké dans un repository github pour faciliter le versioning et la mise à jours des différentes modifications.

