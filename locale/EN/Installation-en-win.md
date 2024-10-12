# Installation (Windows 10):

# Prerequisites

* Qgis
* Git
* [Gdal](https://trac.osgeo.org/osgeo4w/)

Have a Github account and request access to [Skitourenguru](https://github.com/skitourenguru)

Download the Routes repository from skitourenguru:

_In the Windows search bar - cmd: Command Prompt._

````
git clone https://github.com/skitourenguru/Routes.git
````

### PostgreSQL

https://www.enterprisedb.com/downloads/postgres-postgresql-downloads

Choose PostgreSQL Version 16.4, Windows x86-64.

* Click Next until you're asked for a password. Enter "postgres" twice.
* Click Next until the end.

### Stack Builder

* Choose PostgreSQL 16 > Next.
* Choose Spatial Extensions > Postgis 3.4 ...

![Installation_postgis](https://github.com/user-attachments/assets/16838f1f-8170-4289-a4b3-08c87d5eadf2)


### Pgadmin4

Open Pgadmin4, click on Server:

Enter the password given earlier ("postgres").

![Connect_to_server](https://github.com/user-attachments/assets/2e4e8f4e-31c3-4a98-a3fd-0a8cf96b37a0)

Create a database:

Click on the server > right-click on Databases > Create - give a name and accept).

## Insert layers

For this project, at least three layers must be present in the database.

### Segments and compositions:

* In Pgadmin4:

Open a Query Editor ![Query Tool](https://github.com/user-attachments/assets/98c81e6a-cc50-4a23-a265-d993a567a288):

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

CREATE TABLE public.mnt
(
    rid serial NOT NULL,
    rast raster,
    PRIMARY KEY (rid)
);

ALTER TABLE IF EXISTS public.mnt
    OWNER to postgres;

ALTER TABLE IF EXISTS public.segments
    OWNER to postgres;
````
:heavy_exclamation_mark:_Remember to change the SRID!_


* Open OSGeo4W Shell:

````
ogr2ogr -f PostgreSQL "PG:user=postgres password=postgres dbname=<database name>" /xxxx/Country/Country_Segments.geojson
````
````
ogr2ogr -f PostgreSQL "PG:user=postgres password=postgres dbname=<database name>" /xxxx/Country/Country_Compositions.geojson
````

:heavy_exclamation_mark:_Remember to change the database name and the path to the file._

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

### A DEM:

Austria: https://www.data.gv.at/katalog/dataset/b5de6975-417b-4320-afdb-eb2a9e2a1dbf#resources

Open a command prompt:

````
cmd.exe /c chcp 1252
````


````
"C:\Program Files\PostgreSQL\16\bin\raster2pgsql.exe" -t auto -I /path/to/the/dem.tif public.mnt | "C:\Program Files\PostgreSQL\16\bin\psql.exe" -d <database_name> -U <user_name>
````

:heavy_exclamation_mark:_Remember to change the path to the dem, the database name and the username - normally "postgres"._

_(Note, the insertion may take several tens of minutes.)_

## Triggers

Open a Query Editor ![Query Tool](https://github.com/user-attachments/assets/98c81e6a-cc50-4a23-a265-d993a567a288):

Open one by one the files present in Routes/Codes/Triggers. Execute the query each time (f5).

Verify that the triggers are active.

Right-click on the table > Refresh

![Triggers](https://github.com/user-attachments/assets/c8afe997-c2f7-458c-be7f-552ff1efee24)

# Add layers in Qgis

To insert the layers present in the database into Qgis:

* Layer > Add Layer > Add PostGIS Layers

* In the Connections tab > New:

![Screenshot of 2024-10-11 17-33-24](https://github.com/user-attachments/assets/5a7bc86c-4ae9-4665-80a3-34f402656ada)

* Connect

* Then expand the layers under "public", and add Segments and Compositions.

![PostgisLayers](https://github.com/user-attachments/assets/e5835d35-c298-4ec2-817d-bd0615140513)

### Data Sources

To prevent PostgreSQL from conflicting with Qgis, make sure the "Evaluate default values from provider" box is checked.

Project > Properties > Data Sources: Check "Evaluate default values from provider"

![datasources](https://github.com/user-attachments/assets/e722e1dc-c09f-481c-b468-c987f033fb73)


## Styles

It is imperative to change the style of the layers we just added to Qgis. To do this:

* Right-click on the Compositions layer > Properties > Style > Load Style...
* In the Load Style dialog that opens: From file; File - Click on the three little dots ... and select /Styles/Compositions.qml

![Styles](https://github.com/user-attachments/assets/9dd40fe0-aed6-4db6-b70c-201c5202c5d1)


Save the style in the database:

* Right-click on the layer > Properties > Style > Save as Default > Datasource Database

![Save style in DB](https://github.com/user-attachments/assets/b7e532ba-6c1c-43c3-bced-dd69b7220fb4)

## Qgis Macro
To be able to edit the Compositions layer, it is necessary to add a macro to Qgis.

* First, you need to enable them in Preferences > Options > General > Enable macros: Always.

* In Project > Properties > Macros, copy the contents of the file Routes/Codes/macro_qgis.py.

* Change the two variables "db_name=<database_name>" and "group=<name_of_the_group_where_compositions_is>"


Example of a group:

_This allows to put the layer back in the right place, it's not essential, but very convenient._

Verify that it works correctly by reopening Qgis. The attribute table of the compositions layer should open.



## Errors

It is possible to run an SQL query in the background to highlight possible composition errors:

![Error](https://github.com/user-attachments/assets/0c2eb1d6-c3fe-4d1c-a264-f4e70b30bb43)

_(segment 7104 is poorly connected to 7099, an error is then reported)._

* View > Panels > Browser.
* Expand the PostgreSQL tab, then right-click on the database > Execute SQL
* Copy/paste the contents of the file Routes/Codes/snapwarns.sql then Execute.
* Load as new layer (change the name, check Column(s) with unique values: segid, check Geometry column: geom).

![Snapwarns](https://github.com/user-attachments/assets/f35d3182-3d42-4cf6-8dfa-2204b175e6d8)
