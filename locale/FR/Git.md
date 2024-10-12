Github sert de plateforme de correspondance entre skitourenguru et le numérisateur. Pour envoyer les données afin que skitourenguru leur applique les traitements nécessaires avant leur publication, il faut :
* Mettre le répertoire sur la branche principale (main) : 

`git checkout main`

En cas de problème : 

`git stash` puis `git checkout main`

* Exporter les couches : 

Ouvrir la console python de Qgis, cliquer sur Afficher l'éditeur et ouvrir le script /Codes/Export_with_ogr.py

:heavy_exclamation_mark: _Bien penser à changer les quatre variables du début !_

Exécuter. 

* Dans le répertoire, vous pouvez faire `gitk` pour vérifier que les itinéraires modifiés ou ajoutés correspondent bien. 
* Commiter les changements : 

`git commit -am "mettre ici un message pertinent"`

* Les pousser sur Github : 

`git push`

En cas de problème : 
`git pull`

puis exporter les itinéraires à nouveau, commiter et pousser.


## Tag

Le fichier public sur le serveur de skitourenguru, France_Ski.zip, n'est mis-à-jour qu'avec les commits tagués. Cela permet de choisir quelle version des données nous souhaitons publier.

* Lorsqu'un jeu de fichier n'a plus d'erreur et qu'on l'estime prêt à être publié : 

`git tag release_<date>`

`git push origin --tags`
