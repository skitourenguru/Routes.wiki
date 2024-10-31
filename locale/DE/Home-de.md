### Dieses Wiki ist auch auf [:uk: Englisch](https://github.com/skitourenguru/Routes/wiki/home-en) und [:fr: Französisch](https://github.com/skitourenguru/Routes/wiki/Home) verfügbar

Dieses Wiki dient dazu, ein Verfahren zur Digitalisierung eines Skitouren-Routennetzes vorzustellen.
Es ist auf Deutsch, Englisch und Französisch verfügbar (maschinelle Übersetzung).

_Anmerkung zum Vokabular: Ein **Segment** ist der kleinste Teil eines Netzwerks: ein Vektor mit einer eindeutigen Kennung;
eine **Zusammensetzung** ist die Summe mehrerer Segmente, die mehrere Attribute haben kann (Name, Startname, Zielname usw.), aber mindestens eine eindeutige Kennung und die Liste der Segmente, aus denen sie besteht, haben muss. In unserem Fall ist eine Zusammensetzung eine Route, aber in einem Straßennetz zum Beispiel wäre eine Zusammensetzung die Straße Nr. so und so;
ein **Netzwerk** ist der Oberbegriff für alle Segmente und Zusammensetzungen._

## Was dieses Verfahren ermöglicht:

* Aktualisieren einer Zusammensetzung von Segmenten (also einer Route), wenn eines ihrer Segmente in zwei geteilt wird.

[split.webm](https://github.com/user-attachments/assets/87af9ce8-4001-4921-b9a0-393fbf984a69)

* Aktualisieren einer Zusammensetzung von Segmenten, wenn Segmente, die sie bilden, zusammengeführt werden.

[join.webm](https://github.com/user-attachments/assets/4bf377f2-e872-4fe1-8e26-f74653cba57b)

* Anzeigen von Zusammensetzungsfehlern in Echtzeit:
1. Wenn ein Segment falsch verbunden ist

[erreur1.webm](https://github.com/user-attachments/assets/945377dd-2961-43ff-9bcd-8f7b81c7119d)

2. Wenn eine Route falsch zusammengesetzt ist.

[erreur2.webm](https://github.com/user-attachments/assets/b1d56e95-90cd-4a1c-a334-eb33e535fb9f)

## Ziele

Unseres Wissens nach gibt es kein einfaches, rationales und gemeinsames Verfahren zur Digitalisierung eines geografischen Netzwerks (Wasser, Straßen usw.), das diese wenigen Anforderungen erfüllt:

* Jedes geografische Objekt nur einmal zeichnen (es war üblich, um eine neue Route zu erstellen, den Anfang einer anderen kopieren zu müssen, was mühsam und fehleranfällig ist);
* Eine Zusammensetzung in der GIS-Software erstellen (es wurde versucht, die Zusammensetzungen in einer Tabellenkalkulation einzugeben und die Routen nachträglich zu erstellen, was nicht nur schreckliche Kopfschmerzen verursachte, sondern auch viele Fehler durchließ und es nicht ermöglichte, einer Zusammensetzung eine feste Kennung zuzuordnen);
* Eine Zusammensetzung direkt in der GIS-Software visualisieren können (mit der oben beschriebenen Methode waren nur die Segmente sichtbar);
* Als Ergebnis einfache Vektoren (Linestring, d.h. eine Folge von Koordinaten) und keine komplexen Objekte (Multilinestrings, d.h. mehrere Vektoren - punktuell oder polygonal - in einem einzigen geografischen Objekt verbunden) haben.

## Die vorgeschlagene Lösung

Um diese Anforderungen zu erfüllen, haben wir eine Methode entwickelt, die auf PostgreSQL und seiner geografischen Erweiterung PostGIS basiert, die perfekt in QGIS integriert ist.
Diese Wahl basiert auf der Möglichkeit, die PostgreSQL bietet, Aktionen basierend auf einem Ereignis auszulösen (ein Trigger oder Auslöser auf Deutsch).

Beispiel: _Die Route A nach B besteht aus den Segmenten 1, 2, 3. Wenn Segment 3 geteilt wird - um eine neue Route hinzuzufügen -, wird es in zwei Segmente geteilt: 3 und ein neues, das automatisch die letzte verfügbare Kennung erhält (hier 4).
Die Trigger ermöglichen hier, die Zusammensetzung unserer Route A nach B automatisch zu aktualisieren, indem das nach der Teilung von Segment 3 neu erstellte Segment hinzugefügt wird. Die neue Zusammensetzung wird also 1,2,3,4 sein._

## Installation

Um mit der Installation und Konfiguration fortzufahren, klicken Sie [hier](https://github.com/skitourenguru/Routes/wiki/Installation-de-win) oder auf den Reiter Installation.
