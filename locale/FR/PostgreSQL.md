#  Sauvegarde et restauration (Linux)

## Remplacer les couches de la base de données :

En cas de problème, il est possible de remplacer rapidement les couches Segments et Compositions de la base données grâce à un script bash :

- Clique-droit sur /Codes/update_data_from_backup.bash > Propriétés > Exécutable comme programme

- Ouvrir le script et vérifier les deux premières variables :

````
db="nom_de_la_base_de_données"
dossier="/chemin/vers/backup"
````

Pour l'exécuter :
- Clique-droit > Exécuter comme un programme.

## Sauvegarder l'ensemble du serveur :

* Arrêter la base de données :

`sudo systemctl stop postgresql`

* Copier la base de données :

`sudo cp -R /var/lib/postgresql/16/main /vers/où/copier`

### Restaurer :

`sudo cp -R /chemin/du/backup /var/lib/postgresql/16/`

* Changer le propriétaire :

`sudo chown -R postgres:postgres /var/lib/postgresql/16/main`

* Redémarrer le service :

`sudo systemctl start postgresql`


## Sauvegarder une base de données :

* L'exporter :

`pg_dump -U postgres gpx > /chemin/où/sauvegarder/sauvegarde_table_xxx.sql`

* La restaurer :

`psql -h localhost -U postgres -d gpx -f /chemin/où/sauvegarder/sauvegarde_table_xxx.sql`
