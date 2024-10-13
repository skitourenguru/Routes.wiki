# Installation (Windows 10):

# Voraussetzungen

* Qgis
* Git
* [Gdal](https://trac.osgeo.org/osgeo4w/)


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

![Installation_postgis](https://github.com/user-attachments/assets/85136a20-ca6e-4e2b-90b6-0305cc6debb4)

### Pgadmin4

Pgadmin4 öffnen, auf Server klicken:

Das oben angegebene Passwort ("postgres") eingeben.

![Connect_to_server](https://github.com/user-attachments/assets/2ab42df4-4ff8-41a0-a617-813c09fb8b1a)

Eine Datenbank erstellen:

Auf den Server klicken > Rechtsklick auf Datenbanken > Erstellen - einen Namen geben und akzeptieren.

## Ebenen einfügen

Für dieses Projekt müssen mindestens drei Ebenen in der Datenbank vorhanden sein.

### Segmente und Zusammensetzungen:

* In Pgadmin4:

Einen Abfrage-Editor öffnen ![Query_tool](https://github.com/user-attachments/assets/7f05f36a-67a2-4eff-b938-a9f1bd09f58d) :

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

![Trigger_pgadmin](https://github.com/user-attachments/assets/96203336-3688-467a-84f8-820771763da5)

# Ebenen zu Qgis hinzufügen

Um die in der Datenbank vorhandenen Ebenen in Qgis einzufügen:

* Ebene > Ebene hinzufügen > PostGIS-Ebenen hinzufügen

* Im Verbindungen-Tab > Neu:

![Create_postgis_connexion](https://github.com/user-attachments/assets/c65a92c1-bb1b-4309-9f33-2cbc257c5e92)

* Verbinden

* Dann die Ebenen unter "public" erweitern und Segmente und Zusammensetzungen hinzufügen.

![PostgisLayers](https://github.com/user-attachments/assets/d0c1bb09-920e-4789-a08b-50a81c1879d5)

### Datenquellen

Damit PostgreSQL nicht mit Qgis in Konflikt gerät, muss sichergestellt werden, dass das Kontrollkästchen "Standardwerte vom Datenanbieter auswerten" aktiviert ist.

Projekt > Eigenschaften > Datenquellen: "Standardwerte vom Datenanbieter auswerten" aktivieren

![Data_provider_qgis](https://github.com/user-attachments/assets/f2b0005c-a281-4a94-9277-8117e20290aa)

## Stile

Es ist zwingend erforderlich, den Stil der Ebenen zu ändern, die gerade in Qgis integriert wurden. Dazu:

* Rechtsklick auf die Ebene Zusammensetzungen > Eigenschaften > Stil > Stil laden...
* Im sich öffnenden Dialogfeld Stil laden: Aus Datei; Datei - Auf die drei kleinen Punkte klicken ... und /Styles/Compositions.qml auswählen

![Styles](https://github.com/user-attachments/assets/04c0c269-3766-4ecf-9b05-e46fe05c97f7)

Den Stil in der Datenbank speichern:

* Rechtsklick auf die Ebene > Eigenschaften > Stil > Als Standard speichern > Datasource Database

![Save_style_qgis](https://github.com/user-attachments/assets/b67eb82a-eb2d-4e7c-a244-87fc9a66703c)

## Qgis-Makro

Um die Ebene Zusammensetzungen bearbeiten zu können, muss ein Makro zu Qgis hinzugefügt werden.

* Zuerst in Einstellungen > Optionen > Allgemein > Makros aktivieren: Immer.

*  Projekt > Eigenschaften > Makros und kopieren Sie den Inhalt der Datei Routes/Codes/macro_qgis.py.

* Ändern Sie die ersten beiden Variablen (**db_name** und **group**).

_group entspricht der Gruppe, in der die Ebene Compositions in der Qgis-Ebenenoberfläche (links) eingefügt ist. Dies ermöglicht es, die Ebene jedes Mal an dieselbe Stelle zu setzen. Geben Sie denselben Namen in das Makro ein - hier postgres._

![Group_Qgis_layers](https://github.com/user-attachments/assets/9306b562-b780-4b5a-a83d-304f08b929c3)

Überprüfen Sie, ob es korrekt funktioniert, indem Sie Qgis erneut öffnen. Die Attributtabelle der Ebene "Zusammensetzungen" sollte sich öffnen.

## Fehler

Es ist möglich, eine SQL-Abfrage im Hintergrund auszuführen, um mögliche Zusammensetzungsfehler hervorzuheben:

![Bad_snap_Warn](https://github.com/user-attachments/assets/3de63e4b-1213-4d60-8264-2fff283b0a36)

_(Das Segment 7104 ist falsch an 7099 angehängt, ein Fehler wird dann gemeldet)._

* Ansicht > Bedienfelder > Browser.
* Das PostgreSQL-Tab erweitern, dann rechts auf die Datenbank klicken > SQL ausführen
* Den Inhalt der Datei Routes/Codes/snapwarns.sql kopieren und einfügen, dann Ausführen.
* Als neue Ebene laden (Namen ändern, Spalte(n) mit eindeutigen Werten: segid, Geometriespalte: geom ankreuzen).

![Snapwarns](https://github.com/user-attachments/assets/a0de41c4-4679-4827-8d40-747cc29bf498)
