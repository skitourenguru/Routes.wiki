# Installation (Windows 10):

# Voraussetzungen

* Qgis
* Git
* [Gdal](https://trac.osgeo.org/osgeo4w/)

Ein Github-Konto haben und Zugang zu [Skitourenguru](https://github.com/skitourenguru) anfordern

Das Verzeichnis Routes von Skitourenguru herunterladen:

_In der Windows-Suchleiste - cmd: Eingabeaufforderung._

````
git clone https://github.com/skitourenguru/Routes.git
````

### PostgreSQL

https://www.enterprisedb.com/downloads/postgres-postgresql-downloads

PostgreSQL Version 16.4, Windows x86-64 auswählen.

* Weiter bis zur Passwortabfrage. Zweimal "postgres" eingeben.
* Weiter bis zum Ende.

### Stack Builder

* PostgreSQL 16 > Weiter auswählen.
* Spatial Extensions > Postgis 3.4 ... auswählen.

![Installation_postgis](https://github.com/user-attachments/assets/16838f1f-8170-4289-a4b3-08c87d5eadf2)

### Pgadmin4

Pgadmin4 öffnen, auf Server klicken:

Das oben angegebene Passwort ("postgres") eingeben.

![Connect_to_server](https://github.com/user-attachments/assets/2e4e8f4e-31c3-4a98-a3fd-0a8cf96b37a0)

Eine Datenbank erstellen:

Auf den Server klicken > Rechtsklick auf Datenbanken > Erstellen - einen Namen geben und akzeptieren.

## Ebenen einfügen

Für dieses Projekt müssen mindestens drei Ebenen in der Datenbank vorhanden sein.

### Segmente und Zusammensetzungen:

* In Pgadmin4:

Einen Abfrage-Editor öffnen ![Query Tool](https://github.com/user-attachments/assets/98c81e6a-cc50-4a23-a265-d993a567a288):


````
CREATE EXTENSION IF NOT EXISTS postgis;
CREATE EXTENSION IF NOT EXISTS postgis_raster;

CREATE TABLE public.compositions
(
    id serial NOT NULL,
    start text,
    stop text,
    routes text,
    mdiff integer,
    importance integer,
    segments text,
    massif text,
    geom geometry (MULTILINESTRING, <SRID>),
    PRIMARY KEY (id)
);

ALTER TABLE IF EXISTS public.compositions
    OWNER to postgres;

CREATE TABLE public.segments
(
    id integer,
    fid serial NOT NULL,
    importance integer,
    massif text,
    geom geometry(LINESTRING, <SRID>),
    PRIMARY KEY (fid)
);

ALTER TABLE IF EXISTS public.segments
    OWNER to postgres;
````
:heavy_exclamation_mark:_Denken Sie daran, den SRID zu ändern!_

* OSGeo4W Shell öffnen:

````
ogr2ogr -f PostgreSQL "PG:user=postgres password=postgres dbname=<nom de la base>" /xxxx/Pays/Pays_Segments.geojson
````
````
ogr2ogr -f PostgreSQL "PG:user=postgres password=postgres dbname=<nom de la base>" /xxxx/Pays/Pays_Compositions.geojson
````

:heavy_exclamation_mark:_Denken Sie daran, den Datenbanknamen und den Pfad zur Datei zu ändern._

* In Pgadmin4:

````
ALTER TABLE compositions
ALTER segments TYPE INTEGER[] USING string_to_array(segments, ',')::int[];

WITH
    a AS (SELECT compositions.id, st_collect(segments.geom) AS geom
		FROM compositions, UNNEST(segments) AS iti
		JOIN segments ON segments.id = iti
		GROUP BY compositions.id)

	UPDATE compositions
	SET geom = a.geom
	FROM a
	WHERE a.id = compositions.id;

CREATE INDEX compo_index
ON compositions
USING GIST (geom);

CREATE INDEX segments_index
ON compositions
USING GIST (geom);
````

### Ein DEM:

Österreich: https://www.data.gv.at/katalog/dataset/b5de6975-417b-4320-afdb-eb2a9e2a1dbf#resources

Eine Eingabeaufforderung öffnen:

````
cmd.exe /c chcp 1252
````


````
"C:\Program Files\PostgreSQL\16\bin\raster2pgsql.exe" -t auto -I /chemin/vers/le/mnt.tif public.mnt | "C:\Program Files\PostgreSQL\16\bin\psql.exe" -d <nom_de_la_base> -U <nom_de_l_utilisateur>
````

:heavy_exclamation_mark:_Denken Sie daran, den Pfad zum DEM, den Datenbanknamen und den Benutzernamen zu ändern - normalerweise "postgres"._

_(Achtung, das Einfügen kann einige Minuten dauern.)_

## Trigger

Einen Abfrage-Editor öffnen ![Query Tool](https://github.com/user-attachments/assets/98c81e6a-cc50-4a23-a265-d993a567a288):

Die Dateien in Routes/Codes/Triggers nacheinander öffnen. Jedes Mal die Abfrage ausführen (F5).

Überprüfen, ob die Trigger aktiv sind.

Rechtsklick auf die Tabelle > Aktualisieren

![Triggers](https://github.com/user-attachments/assets/c8afe997-c2f7-458c-be7f-552ff1efee24)

# Ebenen zu Qgis hinzufügen

Um die in der Datenbank vorhandenen Ebenen in Qgis einzufügen:

* Ebene > Ebene hinzufügen > PostGIS-Ebenen hinzufügen

* Im Verbindungen-Tab > Neu:

![Capture d’écran du 2024-10-11 17-33-24](https://github.com/user-attachments/assets/5a7bc86c-4ae9-4665-80a3-34f402656ada)

* Verbinden

* Dann die Ebenen unter "public" erweitern und Segmente und Zusammensetzungen hinzufügen.

![PostgisLayers](https://github.com/user-attachments/assets/e5835d35-c298-4ec2-817d-bd0615140513)

### Datenquellen

Damit PostgreSQL nicht mit Qgis in Konflikt gerät, muss sichergestellt werden, dass das Kontrollkästchen "Standardwerte vom Datenanbieter auswerten" aktiviert ist.

Projekt > Eigenschaften > Datenquellen: "Standardwerte vom Datenanbieter auswerten" aktivieren

![datasources](https://github.com/user-attachments/assets/e722e1dc-c09f-481c-b468-c987f033fb73)

## Stile

Es ist zwingend erforderlich, den Stil der Ebenen zu ändern, die gerade in Qgis integriert wurden. Dazu:

* Rechtsklick auf die Ebene Zusammensetzungen > Eigenschaften > Stil > Stil laden...
* Im sich öffnenden Dialogfeld Stil laden: Aus Datei; Datei - Auf die drei kleinen Punkte klicken ... und /Styles/Compositions.qml auswählen

![Styles](https://github.com/user-attachments/assets/9dd40fe0-aed6-4db6-b70c-201c5202c5d1)

Den Stil in der Datenbank speichern:

* Rechtsklick auf die Ebene > Eigenschaften > Stil > Als Standard speichern > Datasource Database

![Save style in DB](https://github.com/user-attachments/assets/b7e532ba-6c1c-43c3-bced-dd69b7220fb4)

## Qgis-Makro

Um die Ebene Zusammensetzungen bearbeiten zu können, muss ein Makro zu Qgis hinzugefügt werden.

* Zuerst in Einstellungen > Optionen > Allgemein > Makros aktivieren: Immer.

* In Projekt > Eigenschaften > Makros den Inhalt der Datei Routes/Codes/macro_qgis.py kopieren und dann OK.

Überprüfen, ob es korrekt funktioniert, indem Qgis neu geöffnet wird. Die Attributtabelle der Ebene Zusammensetzungen sollte sich öffnen.

## Fehler

Es ist möglich, eine SQL-Abfrage im Hintergrund auszuführen, um mögliche Zusammensetzungsfehler hervorzuheben:

![Erreur](https://github.com/user-attachments/assets/0c2eb1d6-c3fe-4d1c-a264-f4e70b30bb43)

_(Das Segment 7104 ist falsch an 7099 angehängt, ein Fehler wird dann gemeldet)._

* Ansicht > Bedienfelder > Browser.
* Das PostgreSQL-Tab erweitern, dann rechts auf die Datenbank klicken > SQL ausführen
* Den Inhalt der Datei Routes/Codes/snapwarns.sql kopieren und einfügen, dann Ausführen.
* Als neue Ebene laden (Namen ändern, Spalte(n) mit eindeutigen Werten: segid, Geometriespalte: geom ankreuzen).

![Snapwarns](https://github.com/user-attachments/assets/f35d3182-3d42-4cf6-8dfa-2204b175e6d8)
