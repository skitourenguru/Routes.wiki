# Installation (Windows 10):

# Prerequisites

* Qgis
* Git
* [Gdal](https://trac.osgeo.org/osgeo4w/)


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

![Installation_postgis](https://github.com/user-attachments/assets/85136a20-ca6e-4e2b-90b6-0305cc6debb4)


### Pgadmin4

Open Pgadmin4, click on Server:

Enter the password given earlier ("postgres").

![Connect_to_server](https://github.com/user-attachments/assets/2ab42df4-4ff8-41a0-a617-813c09fb8b1a)

Create a database:

Click on the server > right-click on Databases > Create - give a name and accept).

## Insert layers

For this project, at least three layers must be present in the database.

### Segments and compositions:

* In Pgadmin4:

Open a Query Editor ![Query_tool](https://github.com/user-attachments/assets/7f05f36a-67a2-4eff-b938-a9f1bd09f58d) :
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

![Trigger_pgadmin](https://github.com/user-attachments/assets/96203336-3688-467a-84f8-820771763da5)

# Add layers in Qgis

To insert the layers present in the database into Qgis:

* Layer > Add Layer > Add PostGIS Layers

* In the Connections tab > New:

![Create_postgis_connexion](https://github.com/user-attachments/assets/c65a92c1-bb1b-4309-9f33-2cbc257c5e92)

* Connect

* Then expand the layers under "public", and add Segments and Compositions.

![PostgisLayers](https://github.com/user-attachments/assets/d0c1bb09-920e-4789-a08b-50a81c1879d5)

### Data Sources

To prevent PostgreSQL from conflicting with Qgis, make sure the "Evaluate default values from provider" box is checked.

Project > Properties > Data Sources: Check "Evaluate default values from provider"

![Data_provider_qgis](https://github.com/user-attachments/assets/f2b0005c-a281-4a94-9277-8117e20290aa)


## Styles

It is imperative to change the style of the layers we just added to Qgis. To do this:

* Right-click on the Compositions layer > Properties > Style > Load Style...
* In the Load Style dialog that opens: From file; File - Click on the three little dots ... and select /Styles/Compositions.qml

![Styles](https://github.com/user-attachments/assets/04c0c269-3766-4ecf-9b05-e46fe05c97f7)


Save the style in the database:

* Right-click on the layer > Properties > Style > Save as Default > Datasource Database

![Save_style_qgis](https://github.com/user-attachments/assets/b67eb82a-eb2d-4e7c-a244-87fc9a66703c)

## Qgis Macro
To be able to edit the Compositions layer, it is necessary to add a macro to Qgis.

* First, you need to enable them in Preferences > Options > General > Enable macros: Always.

* In Project > Properties > Macros, copy the contents of the file Routes/Codes/macro_qgis.py.

* Change the two variables "db_name=<database_name>" and "group=<name_of_the_group_where_compositions_is>"

_group corresponds to the group in which the Compositions layer is inserted in the Qgis Layers interface (on the left). This allows the layer to be put back in the same place each time. Put this same name in the macro - here postgres._

![Group_Qgis_layers](https://github.com/user-attachments/assets/9306b562-b780-4b5a-a83d-304f08b929c3)

Verify that it works correctly by reopening Qgis. The attribute table of the compositions layer should open.

## Errors

It is possible to run an SQL query in the background to highlight possible composition errors:

![Bad_snap_Warn](https://github.com/user-attachments/assets/3de63e4b-1213-4d60-8264-2fff283b0a36)

_(segment 7104 is poorly connected to 7099, an error is then reported)._

* View > Panels > Browser.
* Expand the PostgreSQL tab, then right-click on the database > Execute SQL
* Copy/paste the contents of the file Routes/Codes/snapwarns.sql then Execute.
* Load as new layer (change the name, check Column(s) with unique values: segid, check Geometry column: geom).

![Snapwarns](https://github.com/user-attachments/assets/a0de41c4-4679-4827-8d40-747cc29bf498)
