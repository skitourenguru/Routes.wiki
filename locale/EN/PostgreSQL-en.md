# Backup and Restoration (Linux)

## Replacing database layers:

In case of issues, it's possible to quickly replace the Segments and Compositions layers of the database using a bash script:

- Right-click on /Codes/update_data_from_backup.bash > Properties > Executable as a program

- Open the script and verify the first two variables:

````
db="database_name"
folder="/path/to/backup"
````

To execute it:
- Right-click > Run as a program.

## Backing up the entire server:

* Stop the database:

`sudo systemctl stop postgresql`

* Copy the database:

`sudo cp -R /var/lib/postgresql/16/main /path/to/copy`

### Restore:

`sudo cp -R /path/to/backup /var/lib/postgresql/16/`

* Change the owner:

`sudo chown -R postgres:postgres /var/lib/postgresql/16/main`

* Restart the service:

`sudo systemctl start postgresql`


## Backing up a database:

* Export it:

`pg_dump -U postgres gpx > /path/to/save/backup_table_xxx.sql`

* Restore it:

`psql -h localhost -U postgres -d gpx -f /path/to/save/backup_table_xxx.sql`
