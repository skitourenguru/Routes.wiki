## "Heatmap" with vector layers

It's possible to create a pseudo heatmap using vector layer symbology. This is useful when you have many GPS tracks. To do this:

* Right-click on the vector layer > Properties > Symbology

* At the bottom of the menu, expand the Layer Rendering panel

* To the right of Blending mode and under Feature, expand the menu and choose Addition.

Then you need to carefully choose a color that gives a good result.

![Heatmap](https://github.com/user-attachments/assets/36b3109c-d995-4506-92f7-6fd8d868acaa)

_"Heatmap" of individual GPS data. We can clearly see that the skiers all take roughly the same path (on the left of the image), before diverging, then converging again (on the right)._

## Snapping

As we are working on a network, it should be forbidden to attach two segments to the same vertex, except at their endpoints. This constraint is integrated into the snapping tool.

* Project > Snapping Option

* Choose Advanced Configuration from the dropdown menu to the right of the magnet. Choose as Type: Line Endpoints; as Tolerance: 20; as Units: meters

![snap_options](https://github.com/user-attachments/assets/26504ef3-9632-40fc-aa2c-de9fcaf941ee)

_Snapping option, with the correct settings_

This also makes it easy to find the point to connect when reaching the arrival point or a crossing point.

![snap1](https://github.com/user-attachments/assets/fca81c7d-753a-4d1c-9dfe-078103ff752f)

_While a point is nearby, Snapping cannot be done._

![snap2](https://github.com/user-attachments/assets/c82afc98-d495-4ee6-82fb-432d0903a818)

_Since it's the last point of the segment, Snapping works_

The Snapping icon is now a triangle.

## Smoothing

_If you have loaded the styles present in Routes/Styles/, you have already activated the smoothing option._

### a. Interest of Smoothing

To make segments easier to work with, it can be smart to work with the Smooth option. This allows for a line between two points, but a curve between three.

![smooth1](https://github.com/user-attachments/assets/3171b356-b72a-45ad-b92f-231d5bccd7be) ![smooth2](https://github.com/user-attachments/assets/762d5d7b-1ff5-4819-9b67-e7a2936307f4)

_Three points without smooth_   |   _Three points with smooth_

This can be applied to existing segments. Be careful, if your tracks contained few points, the new line may deviate significantly from the old one.

![smooth3](https://github.com/user-attachments/assets/6e654011-4544-4495-955b-7ce3cdd81e0e)

_Offset between the smooth line and the points._

When working directly with smooth lines, we no longer need to worry about points. Only the lines interest us.

### b. Activation

* Right-Click on the Segments layer > Properties > Symbology

* Under the Single Symbol tab, choose Simple Line.

* In the Symbol layer type dropdown menu, choose Geometry Generator

* In the Geometry type dropdown menu, choose LineString / MultiLineString

Enter the expression:

`smooth($geometry,4)`

![smooth_config](https://github.com/user-attachments/assets/94957006-223d-4bc3-a570-2d66a29a164c)

_What needs to be entered to activate the smoothline option_

Then enter in Simple Line under Geometry Generator the color and size of your segments.

### c. Export the result

Now the segments are smooth lines. But this is just symbology. For your segments to be actually as they appear:

* Toolbox > Vector geometry > Smooth

* You need to enter under Iterations: 4, which corresponds to the 4 we entered in the Geometry Generator formula.

* Run

![smooth_toolbox](https://github.com/user-attachments/assets/5be227f9-38ea-46a2-91fd-923569f7c7cb)

_The smooth algorithm of Qgis._

The Smoothlines we work with correspond exactly to the output file of the Qgis Smooth algorithm.

![smooth_symbology](https://github.com/user-attachments/assets/fe5bb0a5-d831-47de-bd0b-f8d34fe40564) ![smooth_export](https://github.com/user-attachments/assets/9a52b372-f0d7-4b9e-bd5b-0911f1f984e1)

_View of segments with the Geometry_ | _View of segments after the Smooth Generator algorithm_

### d. Simplification

If a smaller file is needed, it's always possible, after running this algorithm, to run the one called Simplify

![smooth_simplify](https://github.com/user-attachments/assets/de75a15e-2742-490e-8e8d-b27f39410f6b)

_View of segments after running the Smooth algorithm and the Simplify algorithm (Simplification method: Distance (Douglas-Peucker), Tolerance: 1 meter)._

## [Errors](https://github.com/skitourenguru/Routes/wiki/Installation#erreurs)
