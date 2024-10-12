## « Heatmap » avec des couches vecteurs

Il est possible grâce à la symbologie des couches vecteurs de créer une pseudo Heatmap. Cela est utile lorsque l’on a beaucoup de traces GPS. Pour ce faire :

* Right-Click sur la couche vecteur > Properties > Symbology

* Tout en bas du menu dérouler le panneau : Layer Rendering

* À droite de Blending mode et sous Feature, dérouler le menu et choisir Addition.

Il faut ensuite choisir avec attention une couleur qui permet de rendre un bon résultat.

![Heatmap](https://github.com/user-attachments/assets/d352e9fd-0319-437b-a6d4-7bccfdf52990)

_« Heatmap » de données GPS individuelles. On voit nettement que les skieurs empruntent à peu près tous un même sentier (à gauche de l’image), avant de diverger, puis de reconverger (à droite)._

## Snapping

Comme nous travaillons sur un réseau, il devrait être interdit d’accrocher deux segments sur un même sommet, sauf à leurs extrémités. Cette contrainte est intégrée à l’outil de snapping.

* Project > Snapping Option

* Choisir dans le menu déroulant à droite de l’aimant Advanced Configuration. Choisir comme Type : Line Endpoints ; comme Tolerance : 20 ; comme Units : meters

![snap_options](https://github.com/user-attachments/assets/2ef7245c-1591-4397-b2ce-b8fccce75078)

_Snapping option, avec les bons renseignements_

Ceci permet en outre de facilement trouver le point à relier lorsqu’on rejoint le point d’arrivé ou un point de croisement.


![snap1](https://github.com/user-attachments/assets/16418e12-bd55-44b5-9af8-f1c8dd2c91b0)

_Alors qu’un point est à proximité le Snapping ne peut se faire._

![snap2](https://github.com/user-attachments/assets/e9e3afcd-359e-4204-b239-c559aaf03161)

_Puisqu’il s’agit du dernier point du segment le Snapping fonctionne_

L’icône de Snapping est désormais un triangle.


## Smoothing

_Si vous avez chargé les styles présents dans Routes/Styles/, vous avez déjà activé l'option de smoothing._

### a. Intérêt du Smoothing

Afin de rendre les segments plus faciles à travailler, il peut être astucieux de travailler avec l’option Smooth. Ceci permet d’avoir une ligne entre deux points, mais une courbe entre trois.

![smooth1](https://github.com/user-attachments/assets/fc9c3fce-c231-4bd3-9fa7-c815d4774874) ![smooth2](https://github.com/user-attachments/assets/d82dc162-3ede-4282-9524-19a5e25faa15)

_Trois points sans smooth_   |   _Trois points avec smooth_

Ceci peut être appliqué sur des segments existants. Attention, si vos traces contenaient peu de points, la nouvelle ligne peu s'éloigner sensiblement de l'ancienne.

![smooth3](https://github.com/user-attachments/assets/76b3a6f7-d925-465e-9c71-c66a4696de35)

_Décalage entre la ligne smooth et les points._

Lorsque l’on travaille directement avec les lignes smooth, nous n’avons plus à nous soucier des points. Seules les lignes nous intéressent.

### b. Activation

* Right-Click sur la couche Segments > Properties > Symbology

* Sous l’onglet Single Symbol, choisir Simple Line.

*Dans le menu déroulant Symbol layer type, choisir Geometry Generator

*Dans le menu déroulant Geometry type, choisir LineString / MultiLineString

Entrer l’expression :

`smooth($geometry,4)`

![smooth_config](https://github.com/user-attachments/assets/8b6afa36-ecd2-41f5-a8cb-e072e296f531)

_Ce qu’il faut renseigner pour activer l’option smoothline_

Renseigner ensuite dans Simple Line sous Geometry Generator la couleur et la taille de vos segments.

### c. Exporter le résultat

Désormais les segments sont des lignes smooth. Mais ceci n’est qu’une symbologie. Pour que vos segments soient effectivement comme ils apparaissent :

* Toolbox > Vector geometry > Smooth

* Il faut rentrer sous Iterations : 4 , qui correspond au 4 que nous avons entrer dans la formule du Geometry Generator.

* Run

![smooth_toolbox](https://github.com/user-attachments/assets/f7e756a6-5ca9-4678-8c8e-bbc710573afb)

_L’algorithme smooth de Qgis._


Les Smoothlines avec lesquels nous travaillons correspondent exactement au fichier de sortie de l’algorithme Smooth de Qgis.

![smooth_symbology](https://github.com/user-attachments/assets/6c4f932f-50ee-4eac-b2a8-0f8aacdfa0fc) ![smooth_export](https://github.com/user-attachments/assets/2477ceb1-04c6-4dbe-afee-dfba20a94ed2)

_Vue de segments avec la Geometry_ | _Vue de segments après l’algorithme Smooth Generator_

### d. Simplification

S’il y a besoin d’un fichier plus petit, il est toujours possible, après avoir fait tourner cette algorithme, de lancer celui qui s’appelle Simplify

![smooth_simplify](https://github.com/user-attachments/assets/8bb69eb3-5177-473f-b496-5d0a77325b33)

_Vue de segments après avoir fait tourner l’algorithme Smooth et l’algorithme Simplify (Simplification method : Distance (Douglas-Peucker), Tolerance : 1 meters)._

## [Erreurs](https://github.com/UlysselaGlisse/Itineraires/wiki/Installation#erreurs)
