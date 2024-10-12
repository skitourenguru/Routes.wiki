# Installation (Ubuntu 24.04):

* Postgresql

`sudo apt install postgresql`
* Postgis

`sudo apt install postgis`
* Pgadmin4

https://www.pgadmin.org/download/pgadmin-4-apt/

## Configuration:
### Postgresql

In a terminal:

`sudo -u postgres psql`

* A psql command prompt opens. Run the following query:

`ALTER USER postgres WITH ENCRYTED PASSWORD 'postgres';`

(Here, we assume that the use of this database is solely local; otherwise, a strong password would have been necessary.)

* Exit the prompt:

`\q`

***
### Pgadmin4

Open Pgadmin4, then create a server:

Choose a name, and fill in the connection tab as follows (the password is the one defined above):

![Connection rules to apply](https://github.com/user-attachments/assets/f82a5c47-a42c-40a4-8bb9-78de7a358dcc)

Create a database (Click on the new server, then right-click on Databases > Create).

Create an extension (right-click on Extensions > Create > choose postgis).

## Insert Layers
For this project, at least three layers must be present in the database. From the terminal:

1. Segments and Compositions:

`ogr2ogr -f PostgreSQL "PG:user=postgres password=postgres dbname=<database_name>" /path/to/layer`

2. A DEM:

`raster2pgsql -t auto -I /path/to/dem.tif public.dem | psql -d <database_name> -U <username>`

## Triggers

Right-click on the database > Query Tool

Copy/paste one by one the contents of the files present in /Codes/Triggers. Execute the query each time (F5).

Verify that the triggers are active.

![Triggers](https://github.com/user-attachments/assets/c8afe997-c2f7-458c-be7f-552ff1efee24)

# Add Layers to Qgis
To insert the layers present in the database into Qgis:

* Layer > Add Layer > Add PostGIS Layers
* In the Connections tab > New:

![Postgis Connection](https://github.com/user-attachments/assets/2b1768de-8c45-4d8f-b540-b00357c7fbe7)
* Test the connection (enter username and password - normally 'postgres' - 'postgres') > OK
* Connect
* Then expand the layers under "public" and add Segments and Compositions.

## Qgis Macro
To be able to edit the Compositions layer, it is necessary to add a macro to Qgis.

* First, enable them in Preferences > Options > General > Enable macros: Always.

* In Project > Properties > Macros, copy the content of the file /Codes/macro_qgis.py then OK.

Verify that it works correctly by reopening Qgis. The attribute table of the Compositions layer should open.

## Errors
It is possible to run an SQL query in the background to highlight possible composition errors:

![Error](https://github.com/user-attachments/assets/0c2eb1d6-c3fe-4d1c-a264-f4e70b30bb43)

(Segment 7104 is incorrectly attached to 7099, an error is then signaled).

* View > Panels > Browser.
* Expand the PostgreSQL tab, then right-click on the database > Execute SQL
* Copy/paste the content of the file /Codes/snapwarns.sql then Execute.
* Load as a new layer (change the name, check Column(s) with unique values: segid, check Geometry column: geom).
