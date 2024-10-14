# Voraussetzungen

* Qgis
* Laden Sie das Routes-Repository von skitourenguru herunter:

````
git clone https://github.com/skitourenguru/Routes.git
````

# Installation (Ubuntu 24.04):

* PostgreSQL

`sudo apt install postgresql`

* PostGIS

`sudo apt install postgis`

* pgAdmin 4

https://www.pgadmin.org/download/pgadmin-4-apt/

## Konfiguration:
### PostgreSQL

In einem Terminal:

`sudo -u postgres psql`

* Eine psql-Eingabeaufforderung öffnet sich. Führen Sie die folgende Abfrage aus:

`ALTER USER postgres WITH ENCRYPTED PASSWORD 'postgres';`

_(Wir gehen hier davon aus, dass diese Datenbank nur lokal verwendet wird, andernfalls sollte ein starkes Passwort erstellt werden.)_


* Verlassen Sie die Eingabeaufforderung:

`\q`


### pgAdmin 4

Öffnen Sie pgAdmin 4 und erstellen Sie dann einen Server:

Wählen Sie einen Namen und füllen Sie die Registerkarte Verbindung wie folgt aus (das Passwort ist das oben definierte):

![New_server_pgadmin](https://github.com/user-attachments/assets/03697e87-f89c-47d5-afd8-5ab06e97ba92)


Erstellen Sie eine Datenbank (Klicken Sie auf den neuen Server, dann Rechtsklick auf Datenbanken > Erstellen).

## Einfügen der Ebenen
Für dieses Projekt müssen mindestens drei Ebenen in der Datenbank vorhanden sein.

### Segmente und Kompositionen:

* In pgAdmin 4:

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


* In einem Terminal:

`ogr2ogr -f PostgreSQL "PG:user=postgres password=postgres dbname=<Datenbankname>" /xxxx/Land/Land_Segments.geojson`

`ogr2ogr -f PostgreSQL "PG:user=postgres password=postgres dbname=<Datenbankname>" /xxxx/Land/Land_Compositions.geojson`

:heavy_exclamation_mark:_Denken Sie daran, den Datenbanknamen und den Pfad zur Datei zu ändern._

* In pgAdmin 4:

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

### Ein DGM:

````
raster2pgsql -t auto -I /pfad/zum/dgm.tif public.dgm | psql -d <Datenbankname> -U <Benutzername>
````

:heavy_exclamation_mark:_Denken Sie daran, den Pfad zum DGM, den Datenbanknamen und den Benutzernamen zu ändern - normalerweise "postgres"._

_(Achtung, das Einfügen kann einige Dutzend Minuten dauern.)_

## Trigger

Rechtsklick auf die Datenbank > Abfrage-Editor

Öffnen Sie nacheinander die Dateien in /Codes/Triggers. Führen Sie jedes Mal die Abfrage aus (F5).

Überprüfen Sie, ob die Trigger aktiv sind.

![Trigger_pgadmin](https://github.com/user-attachments/assets/b6bafa90-e6db-404b-9cdb-53a4a5fa33ba)


# Hinzufügen der Ebenen in QGIS

Um die in der Datenbank vorhandenen Ebenen in QGIS einzufügen:

* Ebene > Ebene hinzufügen > PostGIS-Ebenen hinzufügen
* Auf der Registerkarte Verbindungen > Neu:


![Create_postgis_connexion](https://github.com/user-attachments/assets/4027c29b-af9e-4b95-8585-930a1f051de5)


* Verbindung testen (Benutzername und Passwort eingeben - normalerweise 'postgres' - 'postgres') > OK
* Verbinden
* Erweitern Sie dann die Ebenen unter "public" und fügen Sie Segments und Compositions hinzu.

![PostgisLayers](https://github.com/user-attachments/assets/b6da1fa6-2218-481c-a7fe-07dcf17fffa9)


### Datenquellen

Damit PostgreSQL nicht mit QGIS in Konflikt gerät, müssen Sie überprüfen, ob das Kontrollkästchen "Standardwerte vom Datenanbieter auswerten" aktiviert ist.

Projekt > Eigenschaften > Datenquellen: Aktivieren Sie "Standardwerte vom Datenanbieter auswerten"

![datasources](https://github.com/user-attachments/assets/bf479804-dbdc-4f18-a735-53795a151364)



## Stile

Es ist unbedingt erforderlich, den Stil der Ebenen zu ändern, die wir gerade in QGIS integriert haben. Dazu:

* Rechtsklick auf die Ebene Compositions > Eigenschaften > Stil > Stil laden...
* Im sich öffnenden Dialog Stil laden: From file ; Datei - Klicken Sie auf die drei kleinen Punkte ... und wählen Sie /Styles/Compositions.qml

![Styles](https://github.com/user-attachments/assets/5c9b9e70-9cc2-49d9-8b6e-2a972e23bc83)




## QGIS-Makro
Um die Compositions-Ebene bearbeiten zu können, ist es notwendig, ein Makro zu QGIS hinzuzufügen.

* Zuerst müssen Sie sie in Einstellungen > Optionen > Allgemein > Makros aktivieren: Immer.

* In Projekt > Eigenschaften > Makros, kopieren Sie den Inhalt der Datei /Codes/macro_qgis.py

* Ändern Sie die ersten beiden Variablen (**db_name** und **group**)

_group entspricht der Gruppe, in der die Compositions-Ebene in der QGIS-Ebenenoberfläche (links) eingefügt wird. Dies ermöglicht es, die Ebene jedes Mal an dieselbe Stelle zu setzen. Geben Sie denselben Namen im Makro ein - hier postgres._

![Group_Qgis_layers](https://github.com/user-attachments/assets/dddf71fe-fa20-4d7b-89c5-64169898a483)


Überprüfen Sie, ob es korrekt funktioniert, indem Sie QGIS neu öffnen. Die Attributtabelle der Compositions-Ebene sollte sich öffnen.



## Fehler

Es ist möglich, eine SQL-Abfrage im Hintergrund laufen zu lassen, um mögliche Fehler in den Kompositionen aufzuzeigen:

![Bad_snap_Warn](https://github.com/user-attachments/assets/cfa16281-5030-4997-a5c9-10cfe2c1394c)

_(Das Segment 7104 ist schlecht mit 7099 verbunden, ein Fehler wird dann gemeldet)._

* Ansicht > Bedienfelder > Browser.
* Erweitern Sie die PostgreSQL-Registerkarte, dann Rechtsklick auf die Datenbank > SQL ausführen
* Kopieren/Einfügen Sie den Inhalt der Datei /Codes/snapwarns.sql und führen Sie sie aus.
* Als neue Ebene laden (Namen ändern, Spalte(n) mit eindeutigen Werten aktivieren: segid, Geometriespalte aktivieren: geom).

![Snapwarns](https://github.com/user-attachments/assets/7739cc0c-9450-482a-9e5d-547d3ad613f3)
