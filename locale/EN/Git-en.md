Github serves as a matching platform between skitourenguru and the digitizer. To send the data so that skitourenguru can apply the necessary processing before publication, you need to:
* Put the directory on the main branch (main):

`git checkout main`

In case of problem:

`git stash` then `git checkout main`

* Export the layers:

Open the Qgis python console, click on Show editor and open the script /Codes/Export_with_ogr.py

:heavy_exclamation_mark: _Remember to change the four variables at the beginning!!_

Execute.

* In the directory, you can do `gitk` to check that the modified or added routes correspond correctly.
* Commit the changes:

`git commit -am "put a relevant message here"`

* Push them to Github:

`git push`

In case of problem:
`git pull`

then export the routes again, commit and push.


## Tag

The public file on the skitourenguru server, France_Ski.zip, is only updated with tagged commits. This allows us to choose which version of the data we want to publish.

* When a set of files no longer has errors and we consider it ready for publication:

`git tag release_<date>`

`git push origin --tags`
