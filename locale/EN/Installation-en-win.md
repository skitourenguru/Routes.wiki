# Installation (Windows 10) :

# Prérequis

* Qgis
* Git
* [Gdal](https://trac.osgeo.org/osgeo4w/)

Avoir un compte Github et demander un accès à [Skitourenguru](https://github.com/skitourenguru)

Télécharger le répertoire Routes de skitourenguru :

_Dans la barre de recherche Windows - cmd : Invite de commande._

````
git clone https://github.com/skitourenguru/Routes.git
````

### PostgreSQL

https://www.enterprisedb.com/downloads/postgres-postgresql-downloads

Choisir PostgreSQL Version 16.4, Windows x86-64.

* Faire suivant jusqu'à ce qu'il soit demander un mot de passe. Mettre deux fois "postgres".
* Faire suivant jusqu'à la fin.

### Stack Builder.

* Choisir PostgreSQL 16 > suivant.
* Choisir Spatial Extensions > Postgis 3.4 ...

![Installation_postgis](https://github.com/user-attachments/assets/16838f1f-8170-4289-a4b3-08c87d5eadf2)


### Pgadmin4

Ouvrir Pgadmin4, cliquer sur Serveur :

Renseigner le mot de passe donné plus haut ("postgres").

![Connect_to_server](https://github.com/user-attachments/assets/2e4e8f4e-31c3-4a98-a3fd-0a8cf96b37a0)

Créer une base de données :

Cliquer sur le serveur > clique-droit sur Base de données > Créer - donner un nom et accepté).

## Insérer les couches

Pour ce projet, au moins trois couches doivent être présentes dans la base de données.

### Segments et compositions :

* Dans Pgadmin4 :

Ouvrir un Éditeur de requête  ![Query Tool](https://github.com/user-attachments/assets/98c81e6a-cc50-4a23-a265-d993a567a288) :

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
:heavy_exclamation_mark:_Bien penser à changer le SRID !_


* Ouvrir OSGeo4W Shell :

````
ogr2ogr -f PostgreSQL "PG:user=postgres password=postgres dbname=<nom de la base>" /xxxx/Pays/Pays_Segments.geojson
````
````
ogr2ogr -f PostgreSQL "PG:user=postgres password=postgres dbname=<nom de la base>" /xxxx/Pays/Pays_Compositions.geojson
````

:heavy_exclamation_mark:_Bien penser à changer le nom de la base et le chemin vers le fichier._

* Dans Pgadmin4:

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

### Un MNT :

Autriche : https://www.data.gv.at/katalog/dataset/b5de6975-417b-4320-afdb-eb2a9e2a1dbf#resources

Ouvrir une invite de commande :

````
cmd.exe /c chcp 1252
````


````
"C:\Program Files\PostgreSQL\16\bin\raster2pgsql.exe" -t auto -I /chemin/vers/le/mnt.tif public.mnt | "C:\Program Files\PostgreSQL\16\bin\psql.exe" -d <nom_de_la_base> -U <nom_de_l_utilisateur>
````

:heavy_exclamation_mark:_Bien penser à changer le chemin vers le mnt, le nom de la base et le nom d'utilisateur - normalement "postgres"._

_(Attention, l'insertion peut prendre quelques dizaines de minutes.)_

## Déclencheurs (Triggers)

Ouvrir un Éditeur de requêtes ![Query Tool](https://github.com/user-attachments/assets/98c81e6a-cc50-4a23-a265-d993a567a288) :

Ouvrir un à un les fichiers présents dans Routes/Codes/Triggers. Éxécuter à chaque fois la requête (f5).

Vérifier que les déclencheurs sont bien actifs.

Clique-droit sur la table > Rafraichir

![Triggers](https://github.com/user-attachments/assets/c8afe997-c2f7-458c-be7f-552ff1efee24)

# Ajouter les couches dans Qgis

Pour insérer les couches présentes dans la base de données dans Qgis :

* Couche > Ajouter une couche > Ajouter des couches PostGIS

* Dans l'onglet Connexions > Nouveau :

![Capture d’écran du 2024-10-11 17-33-24](https://github.com/user-attachments/assets/5a7bc86c-4ae9-4665-80a3-34f402656ada)

* Connecter

* Dérouler ensuite les couches sous "public", et ajouter Segments et Compositions.

![PostgisLayers](https://github.com/user-attachments/assets/e5835d35-c298-4ec2-817d-bd0615140513)

### Sources de données

Afin que PostgreSQL ne rentre pas en conflit avec Qgis, il faut vérifier que la case "Évaluer les valeurs par défaut depuis le fournisseur de données" est bien cochée.

Projet > Propriétés > Sources de données : Cocher "Évaluer les valeurs par défaut depuis le fournisseur de données"

![datasources](https://github.com/user-attachments/assets/e722e1dc-c09f-481c-b468-c987f033fb73)


## Styles

Il est impératif de changer le style des couches que l'on vient d'intégrer à Qgis. Pour cela :

* Clique-droit sur la couche Compositions > Propriétés > Style > Charger le style...
* Dans le dialogue qui s'ouvre Charger le style :  From file ; Fichier - Cliquer sur les trois petits points ... et sélectionner /Styles/Compositions.qml

![Styles](https://github.com/user-attachments/assets/9dd40fe0-aed6-4db6-b70c-201c5202c5d1)


Sauvegarder le style dans la base de données :

* Clique-droit sur la couche > Propriétés > Style > Enregistrer par défaut > Datasource Database

![Save style in DB](https://github.com/user-attachments/assets/b7e532ba-6c1c-43c3-bced-dd69b7220fb4)

## Macro Qgis
Pour pouvoir éditer la couche Compositions, il est nécessaire d'ajouter une macro à Qgis.

* Il faut d'abord les activer dans Préférences > Options > Général > Activer les macros : Toujours.

* Dans Projet > Propriétés > Macros, copier le contenu du fichier Routes/Codes/macro_qgis.py.

* Changer les deux variables "db_name=<nom_de_la_bd>" et "group=<nom_du_groupe_où_se_trouve_compositions>"


Exemple de groupe :

_Cela permet de remettre la couche au bon endroit, ce n'est pas essentiel, mais bien pratique._

Vérifier qu'elle fonctionne correctement en réouvrant Qgis. La table d'attributs de la couche compositions devrait s'ouvrir.



## Erreurs

Il est possible de faire tourner une requête sql en arrière-plan, afin de mettre en lumière les erreurs possibles de compositions :

![Erreur](https://github.com/user-attachments/assets/0c2eb1d6-c3fe-4d1c-a264-f4e70b30bb43)

_(le segments 7104 est mal accroché au 7099, un erreur est alors signalée)._

* Vue > Panneaux > Explorateur.
* Dérouler l'onglet PostgreSQL, puis clique-droit sur la base de données > Exécuter le SQL
* Copier/coller le contenu du fichier Routes/Codes/snapwarns.sql puis Exécuter.
* Charger en tant que nouvelle couche (changer le nom, cocher Colonne(s) avec des valeurs uniques : segid, cocher Colonne géométrique : geom).

![Snapwarns](https://github.com/user-attachments/assets/f35d3182-3d42-4cf6-8dfa-2204b175e6d8)
