# Sicherung und Wiederherstellung (Linux)

## Ersetzen der Datenbankschichten:

Bei Problemen ist es möglich, die Segmente und Kompositionen der Datenbank schnell mit einem Bash-Skript zu ersetzen:

- Rechtsklick auf /Codes/update_data_from_backup.bash > Eigenschaften > Als Programm ausführbar

- Öffnen Sie das Skript und überprüfen Sie die ersten beiden Variablen:

````
db="name_der_datenbank"
ordner="/pfad/zum/backup"
````

Zum Ausführen:
- Rechtsklick > Als Programm ausführen.

## Sichern des gesamten Servers:

* Stoppen Sie die Datenbank:

`sudo systemctl stop postgresql`

* Kopieren Sie die Datenbank:

`sudo cp -R /var/lib/postgresql/16/main /wohin/kopieren`

### Wiederherstellen:

`sudo cp -R /pfad/zum/backup /var/lib/postgresql/16/`

* Ändern Sie den Besitzer:

`sudo chown -R postgres:postgres /var/lib/postgresql/16/main`

* Starten Sie den Dienst neu:

`sudo systemctl start postgresql`


## Sichern einer Datenbank:

* Exportieren Sie sie:

`pg_dump -U postgres gpx > /pfad/zum/speichern/backup_tabelle_xxx.sql`

* Stellen Sie sie wieder her:

`psql -h localhost -U postgres -d gpx -f /pfad/zum/speichern/backup_tabelle_xxx.sql`
