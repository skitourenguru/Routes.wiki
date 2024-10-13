## « Heatmap » avec des couches vecteurs

Il est possible grâce à la symbologie des couches vecteurs de créer une pseudo Heatmap. Cela est utile lorsque l’on a beaucoup de traces GPS. Pour ce faire :

* Right-Click sur la couche vecteur > Properties > Symbology

* Tout en bas du menu dérouler le panneau : Layer Rendering

* À droite de Blending mode et sous Feature, dérouler le menu et choisir Addition.

Il faut ensuite choisir avec attention une couleur qui permet de rendre un bon résultat.

![Heatmap](https://github.com/user-attachments/assets/36b3109c-d995-4506-92f7-6fd8d868acaa)

_« Heatmap » de données GPS individuelles. On voit nettement que les skieurs empruntent à peu près tous un même sentier (à gauche de l’image), avant de diverger, puis de reconverger (à droite)._

## Snapping

Comme nous travaillons sur un réseau, il devrait être interdit d’accrocher deux segments sur un même sommet, sauf à leurs extrémités. Cette contrainte est intégrée à l’outil de snapping.

* Project > Snapping Option

* Choisir dans le menu déroulant à droite de l’aimant Advanced Configuration. Choisir comme Type : Line Endpoints ; comme Tolerance : 20 ; comme Units : meters

![snap_options](https://github.com/user-attachments/assets/26504ef3-9632-40fc-aa2c-de9fcaf941ee)


_Snapping option, avec les bons renseignements_

Ceci permet en outre de facilement trouver le point à relier lorsqu’on rejoint le point d’arrivé ou un point de croisement.


![snap1](https://github.com/user-attachments/assets/fca81c7d-753a-4d1c-9dfe-078103ff752f)


_Alors qu’un point est à proximité le Snapping ne peut se faire._


![snap2](https://github.com/user-attachments/assets/c82afc98-d495-4ee6-82fb-432d0903a818)

_Puisqu’il s’agit du dernier point du segment le Snapping fonctionne_

L’icône de Snapping est désormais un triangle.


## Smoothing

_Si vous avez chargé les styles présents dans Routes/Styles/, vous avez déjà activé l'option de smoothing._

### a. Intérêt du Smoothing

Afin de rendre les segments plus faciles à travailler, il peut être astucieux de travailler avec l’option Smooth. Ceci permet d’avoir une ligne entre deux points, mais une courbe entre trois.

![smooth1](https://github.com/user-attachments/assets/3171b356-b72a-45ad-b92f-231d5bccd7be) ![smooth2](https://github.com/user-attachments/assets/762d5d7b-1ff5-4819-9b67-e7a2936307f4)


_Trois points sans smooth_   |   _Trois points avec smooth_

Ceci peut être appliqué sur des segments existants. Attention, si vos traces contenaient peu de points, la nouvelle ligne peu s'éloigner sensiblement de l'ancienne.

![smooth3](https://github.com/user-attachments/assets/6e654011-4544-4495-955b-7ce3cdd81e0e)


_Décalage entre la ligne smooth et les points._

Lorsque l’on travaille directement avec les lignes smooth, nous n’avons plus à nous soucier des points. Seules les lignes nous intéressent.

### b. Activation

* Right-Click sur la couche Segments > Properties > Symbology

* Sous l’onglet Single Symbol, choisir Simple Line.

*Dans le menu déroulant Symbol layer type, choisir Geometry Generator

*Dans le menu déroulant Geometry type, choisir LineString / MultiLineString

Entrer l’expression :

`smooth($geometry,4)`

![smooth_config](https://github.com/user-attachments/assets/94957006-223d-4bc3-a570-2d66a29a164c)


_Ce qu’il faut renseigner pour activer l’option smoothline_

Renseigner ensuite dans Simple Line sous Geometry Generator la couleur et la taille de vos segments.

### c. Exporter le résultat

Désormais les segments sont des lignes smooth. Mais ceci n’est qu’une symbologie. Pour que vos segments soient effectivement comme ils apparaissent :

* Toolbox > Vector geometry > Smooth

* Il faut rentrer sous Iterations : 4 , qui correspond au 4 que nous avons entrer dans la formule du Geometry Generator.

* Run

![smooth_toolbox](https://github.com/user-attachments/assets/5be227f9-38ea-46a2-91fd-923569f7c7cb)


_L’algorithme smooth de Qgis._


Les Smoothlines avec lesquels nous travaillons correspondent exactement au fichier de sortie de l’algorithme Smooth de Qgis.

![smooth_symbology](https://github.com/user-attachments/assets/fe5bb0a5-d831-47de-bd0b-f8d34fe40564) ![smooth_export](https://github.com/user-attachments/assets/9a52b372-f0d7-4b9e-bd5b-0911f1f984e1)

_Vue de segments avec la Geometry_ | _Vue de segments après l’algorithme Smooth Generator_

### d. Simplification

S’il y a besoin d’un fichier plus petit, il est toujours possible, après avoir fait tourner cette algorithme, de lancer celui qui s’appelle Simplify

![smooth_simplify](https://github.com/user-attachments/assets/de75a15e-2742-490e-8e8d-b27f39410f6b)


_Vue de segments après avoir fait tourner l’algorithme Smooth et l’algorithme Simplify (Simplification method : Distance (Douglas-Peucker), Tolerance : 1 meters)._

## [Erreurs](https://github.com/skitourenguru/Routes/wiki/Installation#erreurs)
