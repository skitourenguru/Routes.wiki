## "Heatmap" mit Vektorlayern

Es ist mithilfe der Symbologie von Vektorlayern möglich, eine Pseudo-Heatmap zu erstellen. Dies ist nützlich, wenn man viele GPS-Spuren hat. Dazu:

* Rechtsklick auf den Vektorlayer > Eigenschaften > Symbologie

* Ganz unten im Menü das Panel "Layer-Rendering" ausklappen

* Rechts von "Mischmodus" und unter "Feature" das Menü ausklappen und "Addition" wählen.

Anschließend muss sorgfältig eine Farbe gewählt werden, die ein gutes Ergebnis liefert.

![Heatmap](https://github.com/user-attachments/assets/36b3109c-d995-4506-92f7-6fd8d868acaa)

_"Heatmap" von individuellen GPS-Daten. Man sieht deutlich, dass die Skifahrer alle ungefähr denselben Pfad nehmen (links im Bild), bevor sie auseinandergehen und dann wieder zusammenkommen (rechts)._

## Snapping

Da wir an einem Netzwerk arbeiten, sollte es verboten sein, zwei Segmente an einem gemeinsamen Scheitelpunkt zu verbinden, außer an ihren Endpunkten. Diese Einschränkung ist im Snapping-Werkzeug integriert.

* Projekt > Snapping-Optionen

* Im Dropdown-Menü rechts vom Magnet "Erweiterte Konfiguration" wählen. Als Typ wählen: Linienendpunkte; als Toleranz: 20; als Einheiten: Meter

![snap_options](https://github.com/user-attachments/assets/26504ef3-9632-40fc-aa2c-de9fcaf941ee)

_Snapping-Optionen mit den richtigen Einstellungen_

Dies erleichtert auch das Finden des zu verbindenden Punktes, wenn man den Zielpunkt oder einen Kreuzungspunkt erreicht.

![snap1](https://github.com/user-attachments/assets/fca81c7d-753a-4d1c-9dfe-078103ff752f)

_Obwohl ein Punkt in der Nähe ist, kann das Snapping nicht erfolgen._

![snap2](https://github.com/user-attachments/assets/c82afc98-d495-4ee6-82fb-432d0903a818)

_Da es sich um den letzten Punkt des Segments handelt, funktioniert das Snapping_

Das Snapping-Symbol ist jetzt ein Dreieck.

## Glätten (Smoothing)

_Wenn Sie die in Routes/Styles/ vorhandenen Stile geladen haben, haben Sie die Glättungsoption bereits aktiviert._

### a. Zweck des Glättens

Um die Segmente leichter bearbeitbar zu machen, kann es klug sein, mit der Option "Glätten" zu arbeiten. Dies ermöglicht eine Linie zwischen zwei Punkten, aber eine Kurve zwischen drei Punkten.

![smooth1](https://github.com/user-attachments/assets/3171b356-b72a-45ad-b92f-231d5bccd7be) ![smooth2](https://github.com/user-attachments/assets/762d5d7b-1ff5-4819-9b67-e7a2936307f4)

_Drei Punkte ohne Glättung_   |   _Drei Punkte mit Glättung_

Dies kann auf bestehende Segmente angewendet werden. Achtung: Wenn Ihre Spuren wenige Punkte enthielten, kann sich die neue Linie deutlich von der alten entfernen.

![smooth3](https://github.com/user-attachments/assets/6e654011-4544-4495-955b-7ce3cdd81e0e)

_Versatz zwischen der geglätteten Linie und den Punkten._

Wenn wir direkt mit geglätteten Linien arbeiten, müssen wir uns nicht mehr um die Punkte kümmern. Nur die Linien interessieren uns.

### b. Aktivierung

* Rechtsklick auf den Layer Segmente > Eigenschaften > Symbologie

* Unter der Registerkarte "Einzelsymbol" "Einfache Linie" wählen.

* Im Dropdown-Menü "Symbolebenentyp" "Geometriegenerator" wählen

* Im Dropdown-Menü "Geometrietyp" "LineString / MultiLineString" wählen

Folgenden Ausdruck eingeben:

`smooth($geometry,4)`

![smooth_config](https://github.com/user-attachments/assets/94957006-223d-4bc3-a570-2d66a29a164c)

_Was für die Aktivierung der Glättungsoption einzugeben ist_

Anschließend unter "Einfache Linie" im Geometriegenerator die Farbe und Größe Ihrer Segmente eingeben.

### c. Ergebnis exportieren

Jetzt sind die Segmente geglättete Linien. Aber dies ist nur eine Symbologie. Damit Ihre Segmente tatsächlich so aussehen, wie sie erscheinen:

* Werkzeugkasten > Vektorgeometrie > Glätten

* Unter Iterationen 4 eingeben, was der 4 entspricht, die wir in die Formel des Geometriegenerators eingegeben haben.

* Ausführen

![smooth_toolbox](https://github.com/user-attachments/assets/5be227f9-38ea-46a2-91fd-923569f7c7cb)

_Der Glättungsalgorithmus von QGIS._

Die geglätteten Linien, mit denen wir arbeiten, entsprechen genau der Ausgabedatei des Glättungsalgorithmus von QGIS.

![smooth_symbology](https://github.com/user-attachments/assets/fe5bb0a5-d831-47de-bd0b-f8d34fe40564) ![smooth_export](https://github.com/user-attachments/assets/9a52b372-f0d7-4b9e-bd5b-0911f1f984e1)

_Ansicht von Segmenten mit dem Geometriegenerator_ | _Ansicht von Segmenten nach dem Glättungsalgorithmus_

### d. Vereinfachung

Wenn eine kleinere Datei benötigt wird, ist es nach der Ausführung dieses Algorithmus immer möglich, den Algorithmus "Vereinfachen" auszuführen

![smooth_simplify](https://github.com/user-attachments/assets/de75a15e-2742-490e-8e8d-b27f39410f6b)

_Ansicht von Segmenten nach Ausführung des Glättungsalgorithmus und des Vereinfachungsalgorithmus (Vereinfachungsmethode: Abstand (Douglas-Peucker), Toleranz: 1 Meter)._

## [Fehler](https://github.com/skitourenguru/Routes/wiki/Installation#erreurs)
