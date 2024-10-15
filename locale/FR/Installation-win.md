# Installation (Windows) :

_Procédure d'installation testée sur windows 10._

## Prérequis

* Qgis
* Git
* [Gdal](https://trac.osgeo.org/osgeo4w/)
* Télécharger le répertoire Routes de skitourenguru :

_Dans la barre de recherche Windows - cmd : Invite de commande._

````
git clone https://github.com/skitourenguru/Routes.git
````

### PostgreSQL

https://www.enterprisedb.com/downloads/postgres-postgresql-downloads

Choisir PostgreSQL Version 16.4, Windows x86-64.

* Faire suivant jusqu'à ce qu'il soit demandé un mot de passe. Mettre deux fois "postgres".
* Faire suivant jusqu'à la fin.

### Stack Builder.

* Choisir PostgreSQL 16 > suivant.
* Choisir Spatial Extensions > Postgis 3.4 ...


![Installation_postgis](https://github.com/user-attachments/assets/85136a20-ca6e-4e2b-90b6-0305cc6debb4)

_Ne pas s'inquiéter si Stack Builder reste bloqué un moment, il semble que cela soit normal..._

### Pgadmin4

Ouvrir Pgadmin4, cliquer sur Serveur :

Renseigner le mot de passe donné plus haut ("postgres").

![Connect_to_server](https://github.com/user-attachments/assets/2ab42df4-4ff8-41a0-a617-813c09fb8b1a)


Créer une base de données :

Cliquer sur le serveur > clique-droit sur Base de données > Créer - donner un nom et accepté).

## Insérer les couches

Pour ce projet, au moins trois couches doivent être présentes dans la base de données.

### Segments et compositions :

* Dans Pgadmin4 :

Ouvrir un Éditeur de requête  ![Query_tool](https://github.com/user-attachments/assets/7f05f36a-67a2-4eff-b938-a9f1bd09f58d) :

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
:heavy_exclamation_mark:_Bien penser à changer le SRID !_

Exécuter (f5).


* Ouvrir OSGeo4W Shell :

````
ogr2ogr -f PostgreSQL "PG:user=postgres password=postgres dbname=<nom de la base>" /xxxx/Pays/Pays_Segments.geojson
````
````
ogr2ogr -f PostgreSQL "PG:user=postgres password=postgres dbname=<nom de la base>" /xxxx/Pays/Pays_Compositions.geojson
````

:heavy_exclamation_mark:_Bien penser à changer le nom de la base et le chemin vers le fichier._

_Pour la couche Compositions : la colonne segments que l'on insère doit être de type text_ 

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

Ouvrir un Éditeur de requêtes :

Ouvrir un à un les fichiers présents dans Routes/Codes/Triggers. Éxécuter à chaque fois la requête (f5).

Vérifier que les déclencheurs sont bien actifs.

Clique-droit sur la table > Rafraichir

![Trigger_pgadmin](https://github.com/user-attachments/assets/96203336-3688-467a-84f8-820771763da5)


# Ajouter les couches dans Qgis

Pour insérer les couches présentes dans la base de données dans Qgis :

* Couche > Ajouter une couche > Ajouter des couches PostGIS

* Dans l'onglet Connexions > Nouveau : 

![Postgis_New_Connection](https://github.com/user-attachments/assets/f35d6875-d6bb-49bb-8c1d-a11784411958)

* Cliquer sur ![+](https://github.com/user-attachments/assets/f4792752-604b-4f58-91c2-77031a99f202) : 

* Ajouter un mot de passe principal à Qgis : 

![Global_Password_Qgis](https://github.com/user-attachments/assets/e34d08e9-9324-436a-8063-e305c10512cc)

* Ajouter une authentification pour la base de données : 

![Postgis_authentification](https://github.com/user-attachments/assets/b97a3722-0ecb-438a-bc89-3ac60656751f)


* Dérouler ensuite les couches sous "public", et ajouter Segments et Compositions.

![Capture d’écran du 2024-10-15 12-13-10](https://github.com/user-attachments/assets/218bd1a6-7d79-4e9d-8fea-9f094d4915ad)


### Sources de données

Afin que PostgreSQL ne rentre pas en conflit avec Qgis, il faut vérifier que la case "Évaluer les valeurs par défaut depuis le fournisseur de données" est bien cochée.

Projet > Propriétés > Sources de données : Cocher "Évaluer les valeurs par défaut depuis le fournisseur de données"


![Data_provider_qgis](https://github.com/user-attachments/assets/f2b0005c-a281-4a94-9277-8117e20290aa)


## Styles

Il est impératif de changer le style des couches que l'on vient d'intégrer à Qgis. Pour cela :

* Clique-droit sur la couche Compositions > Propriétés > Style > Charger le style...
* Dans le dialogue qui s'ouvre Charger le style :  From file ; Fichier - Cliquer sur les trois petits points ... et sélectionner /Styles/Compositions.qml


![Styles](https://github.com/user-attachments/assets/04c0c269-3766-4ecf-9b05-e46fe05c97f7)


Sauvegarder le style dans la base de données :

* Clique-droit sur la couche > Propriétés > Style > Enregistrer par défaut > Datasource Database

![Save_style_qgis](https://github.com/user-attachments/assets/b67eb82a-eb2d-4e7c-a244-87fc9a66703c)


## Macro Qgis

Pour pouvoir éditer la couche Compositions, il est nécessaire d'ajouter une macro à Qgis.

* Il faut d'abord les activer dans Préférences > Options > Général > Activer les macros : Toujours.

* Dans Projet > Propriétés > Macros, copier le contenu du fichier Routes/Codes/macro_qgis.py.

* Modifier les deux premières variables (**db_name** et **group**).

_group correspond au groupe dans lequel la couche Compositions est insérée dans l'interface Couches de Qgis (à gauche). Cela permet de remettre la couche au même endroit à chaque fois. Mettre ce même nom dans la macro - ici postgres._

![Group_Qgis_layers](https://github.com/user-attachments/assets/9306b562-b780-4b5a-a83d-304f08b929c3)


Vérifier qu'elle fonctionne correctement en réouvrant Qgis. La table d'attributs de la couche compositions devrait s'ouvrir.


## Erreurs

Il est possible de faire tourner une requête sql en arrière-plan, afin de mettre en lumière les erreurs possibles de compositions :

![Bad_snap_Warn](https://github.com/user-attachments/assets/3de63e4b-1213-4d60-8264-2fff283b0a36)


_(le segments 7104 est mal accroché au 7099, un erreur est alors signalée)._

* Vue > Panneaux > Explorateur.
* Dérouler l'onglet PostgreSQL, puis clique-droit sur la base de données > Exécuter le SQL
* Copier/coller le contenu du fichier Routes/Codes/snapwarns.sql puis Exécuter.
* Charger en tant que nouvelle couche (changer le nom, cocher Colonne(s) avec des valeurs uniques : segid, cocher Colonne géométrique : geom).

![Snapwarns](https://github.com/user-attachments/assets/a0de41c4-4679-4827-8d40-747cc29bf498)
