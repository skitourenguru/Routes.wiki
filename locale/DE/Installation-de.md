# Installation (Ubuntu 24.04):

* Postgresql

`sudo apt install postgresql`
* Postgis

`sudo apt install postgis`
* Pgadmin4

https://www.pgadmin.org/download/pgadmin-4-apt/

## Konfiguration:
### Postgresql

In einem Terminal:

`sudo -u postgres psql`

* Ein psql-Befehlsfenster öffnet sich. Führen Sie die folgende Abfrage aus:

`ALTER USER postgres WITH ENCRYTED PASSWORD 'postgres';`

(Hier gehen wir davon aus, dass die Nutzung dieser Datenbank rein lokal erfolgt; andernfalls wäre ein starkes Passwort erforderlich.)

* Befehlsfenster verlassen:

`\q`

***
### Pgadmin4

Pgadmin4 öffnen und dann einen Server erstellen:

Einen Namen wählen und das Verbindungsfeld wie folgt ausfüllen (das Passwort ist das oben definierte):

![Verbindungsregeln anwenden](https://github.com/user-attachments/assets/f82a5c47-a42c-40a4-8bb9-78de7a358dcc)

Eine Datenbank erstellen (Auf den neuen Server klicken, dann mit der rechten Maustaste auf Datenbanken > Erstellen).

Eine Erweiterung erstellen (mit der rechten Maustaste auf Erweiterungen > Erstellen > postgis auswählen).

## Ebenen einfügen
Für dieses Projekt müssen mindestens drei Ebenen in der Datenbank vorhanden sein. Vom Terminal aus:

1. Segmente und Zusammensetzungen:

`ogr2ogr -f PostgreSQL "PG:user=postgres password=postgres dbname=<Datenbankname>" /Pfad/zur/Ebene`

2. Ein DEM:

`raster2pgsql -t auto -I /Pfad/zum/dem.tif public.dem | psql -d <Datenbankname> -U <Benutzername>`

## Trigger

Mit der rechten Maustaste auf die Datenbank > Abfrage-Editor

Den Inhalt der Dateien in /Codes/Triggers nacheinander kopieren und einfügen. Die Abfrage jedes Mal ausführen (F5).

Überprüfen, ob die Trigger aktiv sind.

![Trigger](https://github.com/user-attachments/assets/c8afe997-c2f7-458c-be7f-552ff1efee24)

# Ebenen zu Qgis hinzufügen
Um die in der Datenbank vorhandenen Ebenen in Qgis einzufügen:

* Ebene > Ebene hinzufügen > PostGIS-Ebenen hinzufügen
* Im Verbindungen-Tab > Neu:

![Postgis-Verbindung](https://github.com/user-attachments/assets/2b1768de-8c45-4d8f-b540-b00357c7fbe7)
* Verbindung testen (Benutzername und Passwort eingeben - normalerweise 'postgres' - 'postgres') > OK
* Verbinden
* Dann die Ebenen unter "public" erweitern und Segmente und Zusammensetzungen hinzufügen.

## Qgis-Makro
Um die Zusammensetzungsebene bearbeiten zu können, muss ein Makro zu Qgis hinzugefügt werden.

* Zuerst in Einstellungen > Optionen > Allgemein > Makros aktivieren: Immer.

* In Projekt > Eigenschaften > Makros den Inhalt der Datei /Codes/macro_qgis.py kopieren und dann OK.

Überprüfen, ob es korrekt funktioniert, indem Qgis neu geöffnet wird. Die Attributtabelle der Zusammensetzungsebene sollte sich öffnen.

## Fehler
Es ist möglich, eine SQL-Abfrage im Hintergrund auszuführen, um mögliche Zusammensetzungsfehler hervorzuheben:

![Fehler](https://github.com/user-attachments/assets/0c2eb1d6-c3fe-4d1c-a264-f4e70b30bb43)

(Segment 7104 ist falsch an 7099 angehängt, ein Fehler wird dann gemeldet).

* Ansicht > Bedienfelder > Browser.
* Das PostgreSQL-Tab erweitern, dann mit der rechten Maustaste auf die Datenbank > SQL ausführen
* Den Inhalt der Datei /Codes/snapwarns.sql kopieren und einfügen, dann Ausführen.
* Als neue Ebene laden (Namen ändern, Spalte(n) mit eindeutigen Werten: segid, Geometriespalte: geom ankreuzen).
