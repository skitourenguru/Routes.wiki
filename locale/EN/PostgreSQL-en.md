# Replacing database layers:

In case of problems, it is possible to quickly replace the Segments and Compositions layers of the database.

## Windows

* In Pgadmin4 or in Qgis > Explorer > PostgreSQL > <database name> > Right-click > Execute SQL

````

TRUNCATE TABLE compositions, segments;

ALTER TABLE compositions
DISABLE TRIGGER ALL;

ALTER TABLE segments
DISABLE TRIGGER ALL;

````

* In a terminal:
````
ogr2ogr -f PostgreSQL "PG:user=postgres password=postgres dbname=test" /path/to/Routes/Country/Country_Compositions.geojson &&

ogr2ogr -f PostgreSQL "PG:user=postgres password=postgres dbname=test" /path/to/Routes/Country/Country_Segments.geojson

````

:heavy_exclamation_mark:_Remember to change the database name and the paths to the layers_

* In Pgadmin4 or Qgis:

````
-- Enable again the triggers

ALTER TABLE compositions
ENABLE TRIGGER ALL;

ALTER TABLE segments
ENABLE TRIGGER ALL;

-- Insert a first time geometry into compositions layer.

WITH
    a AS (SELECT compositions.id, st_collect(segments.geom) AS geom
  FROM compositions, UNNEST(segments) AS iti
  JOIN segments ON segments.id = iti
  GROUP BY compositions.id)

 UPDATE compositions
 SET geom = a.geom
 FROM a
 WHERE a.id = compositions.id;
````

## Linux

With a bash script:

- Right-click on /Codes/update_data_from_backup.bash > Properties > Executable as program

- Open the script and check the first two variables:

````
db="database_name"
folder="/path/to/backup"
````

To execute it:
- Right-click > Run as a program.

#  Backup and restore (Linux)

## Backup the entire server:

* Stop the database:

`sudo systemctl stop postgresql`

* Copy the database:

`sudo cp -R /var/lib/postgresql/16/main /where/to/copy`

### Restore:

`sudo cp -R /path/to/backup /var/lib/postgresql/16/`

* Change the owner:

`sudo chown -R postgres:postgres /var/lib/postgresql/16/main`

* Restart the service:

`sudo systemctl start postgresql`


## Backup a database:

* Export it:

`pg_dump -U postgres gpx > /path/where/to/save/backup_table_xxx.sql`

* Restore it:

`psql -h localhost -U postgres -d gpx -f /path/where/to/save/backup_table_xxx.sql`
