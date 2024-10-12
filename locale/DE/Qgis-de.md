## "Heatmap" mit Vektorlayern

Es ist mithilfe der Symbologie von Vektorlayern möglich, eine Pseudo-Heatmap zu erstellen. Dies ist nützlich, wenn man viele GPS-Spuren hat. Dazu:

* Rechtsklick auf den Vektorlayer > Eigenschaften > Symbologie

* Ganz unten im Menü das Panel "Layer-Rendering" ausklappen

* Rechts von "Mischmodus" und unter "Feature" das Menü ausklappen und "Addition" wählen.

Anschließend muss sorgfältig eine Farbe gewählt werden, die ein gutes Ergebnis liefert.

![Heatmap](https://github.com/user-attachments/assets/d352e9fd-0319-437b-a6d4-7bccfdf52990)

_"Heatmap" von individuellen GPS-Daten. Man sieht deutlich, dass die Skifahrer alle ungefähr denselben Pfad nehmen (links im Bild), bevor sie auseinandergehen und dann wieder zusammenkommen (rechts)._

## Snapping

Da wir an einem Netzwerk arbeiten, sollte es verboten sein, zwei Segmente an einem gemeinsamen Scheitelpunkt zu verbinden, außer an ihren Endpunkten. Diese Einschränkung ist im Snapping-Werkzeug integriert.

* Projekt > Snapping-Optionen

* Im Dropdown-Menü rechts vom Magnet "Erweiterte Konfiguration" wählen. Als Typ wählen: Linienendpunkte; als Toleranz: 20; als Einheiten: Meter

![snap_options](https://github.com/user-attachments/assets/2ef7245c-1591-4397-b2ce-b8fccce75078)

_Snapping-Optionen mit den richtigen Einstellungen_

Dies erleichtert auch das Finden des zu verbindenden Punktes, wenn man den Zielpunkt oder einen Kreuzungspunkt erreicht.

![snap1](https://github.com/user-attachments/assets/16418e12-bd55-44b5-9af8-f1c8dd2c91b0)

_Obwohl ein Punkt in der Nähe ist, kann das Snapping nicht erfolgen._

![snap2](https://github.com/user-attachments/assets/e9e3afcd-359e-4204-b239-c559aaf03161)

_Da es sich um den letzten Punkt des Segments handelt, funktioniert das Snapping_

Das Snapping-Symbol ist jetzt ein Dreieck.

## Glätten (Smoothing)

_Wenn Sie die in Routes/Styles/ vorhandenen Stile geladen haben, haben Sie die Glättungsoption bereits aktiviert._

### a. Zweck des Glättens

Um die Segmente leichter bearbeitbar zu machen, kann es klug sein, mit der Option "Glätten" zu arbeiten. Dies ermöglicht eine Linie zwischen zwei Punkten, aber eine Kurve zwischen drei Punkten.

![smooth1](https://github.com/user-attachments/assets/fc9c3fce-c231-4bd3-9fa7-c815d4774874) ![smooth2](https://github.com/user-attachments/assets/d82dc162-3ede-4282-9524-19a5e25faa15)

_Drei Punkte ohne Glättung_   |   _Drei Punkte mit Glättung_

Dies kann auf bestehende Segmente angewendet werden. Achtung: Wenn Ihre Spuren wenige Punkte enthielten, kann sich die neue Linie deutlich von der alten entfernen.

![smooth3](https://github.com/user-attachments/assets/76b3a6f7-d925-465e-9c71-c66a4696de35)

_Versatz zwischen der geglätteten Linie und den Punkten._

Wenn wir direkt mit geglätteten Linien arbeiten, müssen wir uns nicht mehr um die Punkte kümmern. Nur die Linien interessieren uns.

### b. Aktivierung

* Rechtsklick auf den Layer Segmente > Eigenschaften > Symbologie

* Unter der Registerkarte "Einzelsymbol" "Einfache Linie" wählen.

* Im Dropdown-Menü "Symbolebenentyp" "Geometriegenerator" wählen

* Im Dropdown-Menü "Geometrietyp" "LineString / MultiLineString" wählen

Folgenden Ausdruck eingeben:

`smooth($geometry,4)`

![smooth_config](https://github.com/user-attachments/assets/8b6afa36-ecd2-41f5-a8cb-e072e296f531)

_Was für die Aktivierung der Glättungsoption einzugeben ist_

Anschließend unter "Einfache Linie" im Geometriegenerator die Farbe und Größe Ihrer Segmente eingeben.

### c. Ergebnis exportieren

Jetzt sind die Segmente geglättete Linien. Aber dies ist nur eine Symbologie. Damit Ihre Segmente tatsächlich so aussehen, wie sie erscheinen:

* Werkzeugkasten > Vektorgeometrie > Glätten

* Unter Iterationen 4 eingeben, was der 4 entspricht, die wir in die Formel des Geometriegenerators eingegeben haben.

* Ausführen

![smooth_toolbox](https://github.com/user-attachments/assets/f7e756a6-5ca9-4678-8c8e-bbc710573afb)

_Der Glättungsalgorithmus von QGIS._

Die geglätteten Linien, mit denen wir arbeiten, entsprechen genau der Ausgabedatei des Glättungsalgorithmus von QGIS.

![smooth_symbology](https://github.com/user-attachments/assets/6c4f932f-50ee-4eac-b2a8-0f8aacdfa0fc) ![smooth_export](https://github.com/user-attachments/assets/2477ceb1-04c6-4dbe-afee-dfba20a94ed2)

_Ansicht von Segmenten mit dem Geometriegenerator_ | _Ansicht von Segmenten nach dem Glättungsalgorithmus_

### d. Vereinfachung

Wenn eine kleinere Datei benötigt wird, ist es nach der Ausführung dieses Algorithmus immer möglich, den Algorithmus "Vereinfachen" auszuführen

![smooth_simplify](https://github.com/user-attachments/assets/8bb69eb3-5177-473f-b496-5d0a77325b33)

_Ansicht von Segmenten nach Ausführung des Glättungsalgorithmus und des Vereinfachungsalgorithmus (Vereinfachungsmethode: Abstand (Douglas-Peucker), Toleranz: 1 Meter)._

## [Fehler](https://github.com/UlysselaGlisse/Itineraires/wiki/Installation#erreurs)
