### Prérequis :
Ajouter un repo distant :

`git remote add origin https://github.com/Robinda/Snippets.git`

### Ajouter au repo distant :
1. Obtenir un status sur l'état du versioning (résumé des fichiers qui sont en _staging_ et des fichiers non suivis) : 

   `git status`

2. Staging (ajout des dossiers/fichiers à suivre lors du prochain commit) :

   `git add <MonDossier>` (_stage_ de tous les fichiers contenus dans ce dossier)

   `git add <MonDossier/mon_fichier.java>` (_stage_ d'un fichier spécifique)

   `git add *.java` (_stage_ tous les fichier finissant par .java)
   
   `git add --all` (_stage_ tous les fichiers, même les ajouts et les suppressions)

3. Commiter :

   `git commit` (ouvre un éditeur pour insérer le message du commit)

   `git commit -m "Message pour le commit"` (message inclus)

   `git commit <path/vers/le/fichier/mon_fichier.java> -m '{message_du_commit}'` (commit spécifique pour un fichier)


4. Pusher le tout sur le remote :

   `git push -u origin master `




***

### Autres commandes : 

- Mettre à jour le dépôt local

  `git pull`

- Mettre à jour le dépôt local d'une branch spécifique

  `git pull origin MA_BRANCH`

- Envoyer ses commits vers le dépôt distant : 

  `git push`

- Envoyer ses commits vers le dépôt distant sur une branch spécifique

  `git push origin MA_BRANCH`

