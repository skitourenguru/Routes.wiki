# Prerequisites

* Qgis
* Download the skitourenguru Routes repository:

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

## Configuration:
### PostgreSQL

In a terminal:

`sudo -u postgres psql`

* A psql command prompt opens. Execute the following query:

`ALTER USER postgres WITH ENCRYPTED PASSWORD 'postgres';`

_(We consider here that the use of this database is only local, otherwise it would have been necessary to create a strong password.)_


* Exit the prompt:

`\q`


### pgAdmin 4

Open pgAdmin 4, then create a server:

Choose a name, and fill in the connection tab as follows (the password is the one we defined above):

![New_server_pgadmin](https://github.com/user-attachments/assets/03697e87-f89c-47d5-afd8-5ab06e97ba92)


Create a database (Click on the new server, then right-click on databases > Create).

## Insert layers
For this project, at least three layers must be present in the database.

### Segments and compositions:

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
:warning:_Remember to change the SRID!_


* In a terminal:

`ogr2ogr -f PostgreSQL "PG:user=postgres password=postgres dbname=<database name>" /xxxx/Country/Country_Segments.geojson`

`ogr2ogr -f PostgreSQL "PG:user=postgres password=postgres dbname=<database name>" /xxxx/Country/Country_Compositions.geojson`

:warning:_Remember to change the database name and the path to the file._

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

### A DEM:

````
raster2pgsql -t auto -I /path/to/the/dem.tif public.dem | psql -d <database_name> -U <user_name>
````

:warning:_Remember to change the path to the DEM, the database name and the username - normally "postgres"._

_(Note that the insertion may take several tens of minutes.)_

## Triggers

Right-click on the database > Query Tool

Open one by one the files present in /Codes/Triggers. Execute the query each time (F5).

Check that the triggers are active.

![Trigger_pgadmin](https://github.com/user-attachments/assets/b6bafa90-e6db-404b-9cdb-53a4a5fa33ba)


# Add layers in QGIS

To insert the layers present in the database into QGIS:

* Layer > Add Layer > Add PostGIS Layers
* In the Connections tab > New:


![Create_postgis_connexion](https://github.com/user-attachments/assets/4027c29b-af9e-4b95-8585-930a1f051de5)


* Test the connection (enter username and password - normally 'postgres' - 'postgres') > OK
* Connect
* Then expand the layers under "public", and add Segments and Compositions.

![PostgisLayers](https://github.com/user-attachments/assets/b6da1fa6-2218-481c-a7fe-07dcf17fffa9)


### Data Sources

To prevent PostgreSQL from conflicting with QGIS, make sure the "Evaluate default values from provider" box is checked.

Project > Properties > Data Sources: Check "Evaluate default values from provider"

![datasources](https://github.com/user-attachments/assets/bf479804-dbdc-4f18-a735-53795a151364)



## Styles

It is imperative to change the style of the layers we have just integrated into QGIS. To do this:

* Right-click on the Compositions layer > Properties > Style > Load Style...
* In the Load Style dialog that opens: From file; File - Click on the three small dots ... and select /Styles/Compositions.qml

![Styles](https://github.com/user-attachments/assets/5c9b9e70-9cc2-49d9-8b6e-2a972e23bc83)




## QGIS Macro
To be able to edit the Compositions layer, it is necessary to add a macro to QGIS.

* First, you need to enable them in Settings > Options > General > Enable macros: Always.

* In Project > Properties > Macros, copy the contents of the file /Codes/macro_qgis.py

* Change the first two variables (**db_name** and **group**)

_group corresponds to the group in which the Compositions layer is inserted in the QGIS Layers interface (on the left). This allows to put the layer back in the same place each time. Put this same name in the macro - here postgres._

![Group_Qgis_layers](https://github.com/user-attachments/assets/dddf71fe-fa20-4d7b-89c5-64169898a483)


Check that it works correctly by reopening QGIS. The attribute table of the compositions layer should open.



## Errors

It is possible to run an SQL query in the background to highlight possible composition errors:

![Bad_snap_Warn](https://github.com/user-attachments/assets/cfa16281-5030-4997-a5c9-10cfe2c1394c)

_(segment 7104 is poorly snapped to 7099, an error is then reported)._

* View > Panels > Browser.
* Expand the PostgreSQL tab, then right-click on the database > Execute SQL
* Copy/paste the contents of the file /Codes/snapwarns.sql then Execute.
* Load as new layer (change the name, check Column(s) with unique values: segid, check Geometry column: geom).

![Snapwarns](https://github.com/user-attachments/assets/7739cc0c-9450-482a-9e5d-547d3ad613f3)
