### Prérequis :
Ajouter un repo distant :

`git remote add origin https://github.com/Robinda/Snippets.git`

### Ajouter au repo distant :
1. Vérifier le status du repo (savoir s'il y a des fichiers à commiter, si le repo _local_ est bien synchro le _remote_, etc.) : 

   `git status`

2. Ajouter un dossier/fichier pour pouvoir le push sur le remote :

   `git add MonDossier` (pour un dossier parent)

   OU

   `git add MonDossier/mon_fichier.java` (pour un fichier spécifique)

3. Commiter :

   `git commit path/vers/le/fichier/mon_fichier.java -m '{your_message}'`

4. Pusher le tout sur le remote :

   `git push -u origin master `
