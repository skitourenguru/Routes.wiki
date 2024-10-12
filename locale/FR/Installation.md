# Prérequis

* Qgis
* Git

Avoir un compte Github et demander un accès à [Skitourenguru](https://github.com/skitourenguru)

Télécharger le répertoire Routes de skitourenguru :

````
git clone https://github.com/skitourenguru/Routes.git
````
# Installation (Ubuntu 24.04) :

* Postgresql

`sudo apt install postgresql`

* Postgis

`sudo apt install postgis`

* Pgadmin4

https://www.pgadmin.org/download/pgadmin-4-apt/

## Configuration :
### Postgresql

Dans un terminal :

`sudo -u postgres psql`

* Une invite de commande psql s'ouvre. Faire la requête suivante :

`ALTER USER postgres WITH ENCRYTED PASSWORD 'postgres';`

_(On considère ici que l'usage de cette base de données est uniquement local, sinon il aurait fallu créer un mot de passe fort.)_


* Quitter l'invite :

`\q`


### Pgadmin4

Ouvrir Pgadmin4, puis créer un serveur :

Choisir un nom, et remplir l'onglet connexion comme suit (le mot de passe est celui qu'on a défini ci-dessus) :

![Connexion rules to apply](https://github.com/user-attachments/assets/f82a5c47-a42c-40a4-8bb9-78de7a358dcc)

Créer une base de données (Clique sur le nouveau serveur, puis clique-droit sur base de données > Créer).

## Insérer les couches
Pour ce projet, au moins trois couches doivent être présentes dans la base de données.

### Segments et compositions :

* Dans Pgadmin4 :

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


* Dans un terminal :

`ogr2ogr -f PostgreSQL "PG:user=postgres password=postgres dbname=<nom de la base>" /xxxx/Pays/Pays_Segments.geojson`

`ogr2ogr -f PostgreSQL "PG:user=postgres password=postgres dbname=<nom de la base>" /xxxx/Pays/Pays_Compositions.geojson`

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

````
raster2pgsql -t auto -I /chemin/vers/le/mnt.tif public.mnt | psql -d <nom_de_la_base> -U <nom_de_l_utilisateur>
````

:heavy_exclamation_mark:_Bien penser à changer le chemin vers le mnt, le nom de la base et le nom d'utilisateur - normalement "postgres"._

_(Attention, l'insertion peut prendre quelques dizaines de minutes.)_

## Déclencheurs (Triggers)

Clique-droit sur la base de données > Éditeur de requêtes

Ouvrir un à un les fichiers présents dans /Codes/Triggers. Éxécuter à chaque fois la requête (f5).

Vérifier que les déclencheurs sont bien actifs.

![Triggers](https://github.com/user-attachments/assets/c8afe997-c2f7-458c-be7f-552ff1efee24)

# Ajouter les couches dans Qgis

Pour insérer les couches présentes dans la base de données dans Qgis :

* Couche > Ajouter une couche > Ajouter des couches PostGIS
* Dans l'onglet Connexions > Nouveau :

![Connexion Postgis](https://github.com/user-attachments/assets/2b1768de-8c45-4d8f-b540-b00357c7fbe7)

* Tester la connexion (renseigner utilisateur et mot de passe - normalement 'postgres' - 'postgres') > OK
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



## Macro Qgis
Pour pouvoir éditer la couche Compositions, il est nécessaire d'ajouter une macro à Qgis.

* Il faut d'abord les activer dans Préférences > Options > Général > Activer les macros : Toujours.

* Dans Projet > Propriétés > Macros, copier le contenu du fichier /Codes/macro_qgis.py puis OK.

Vérifier qu'elle fonctionne correctement en réouvrant Qgis. La table d'attributs de la couche compositions devrait s'ouvrir.



## Erreurs

Il est possible de faire tourner une requête sql en arrière-plan, afin de mettre en lumière les erreurs possibles de compositions :

![Erreur](https://github.com/user-attachments/assets/0c2eb1d6-c3fe-4d1c-a264-f4e70b30bb43)

_(le segments 7104 est mal accroché au 7099, un erreur est alors signalée)._

* Vue > Panneaux > Explorateur.
* Dérouler l'onglet PostgreSQL, puis clique-droit sur la base de données > Exécuter le SQL
* Copier/coller le contenu du fichier /Codes/snapwarns.sql puis Exécuter.
* Charger en tant que nouvelle couche (changer le nom, cocher Colonne(s) avec des valeurs uniques : segid, cocher Colonne géométrique : geom).

![Snapwarns](https://github.com/user-attachments/assets/f35d3182-3d42-4cf6-8dfa-2204b175e6d8)
