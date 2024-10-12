Github dient als Plattform für den Austausch zwischen Skitourenguru und dem Digitalisierer. Um die Daten zur Verarbeitung an Skitourenguru zu senden, bevor sie veröffentlicht werden, müssen Sie:

* Das Verzeichnis auf den Hauptzweig (main) setzen:

`git checkout main`

Bei Problemen:

`git stash` dann `git checkout main`

* Exportieren Sie die Ebenen:

Öffnen Sie die Python-Konsole in Qgis, klicken Sie auf "Editor anzeigen" und öffnen Sie das Skript /Codes/Export_with_ogr.py

:heavy_exclamation_mark: _Denken Sie daran, die vier Variablen am Anfang zu ändern!_

Ausführen.

* Im Verzeichnis können Sie `gitk` ausführen, um zu überprüfen, ob die geänderten oder hinzugefügten Routen korrekt sind.
* Änderungen committen:

`git commit -am "hier eine relevante Nachricht einfügen"`

* Auf Github pushen:

`git push`

Bei Problemen:
`git pull`

dann die Routen erneut exportieren, committen und pushen.


## Tag

Die öffentliche Datei auf dem Server von Skitourenguru, France_Ski.zip, wird nur mit getaggten Commits aktualisiert. Dies ermöglicht es uns, zu wählen, welche Version der Daten wir veröffentlichen möchten.

* Wenn ein Datensatz keine Fehler mehr enthält und als veröffentlichungsbereit eingeschätzt wird:

`git tag release_<datum>`

`git push origin --tags`
