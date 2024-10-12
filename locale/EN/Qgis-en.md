## "Heatmap" with vector layers

It's possible to create a pseudo heatmap using vector layer symbology. This is useful when you have many GPS tracks. To do this:

* Right-click on the vector layer > Properties > Symbology

* At the bottom of the menu, expand the Layer Rendering panel

* To the right of Blending mode and under Feature, expand the menu and choose Addition.

Then you need to carefully choose a color that gives a good result.

![Heatmap](https://github.com/user-attachments/assets/d352e9fd-0319-437b-a6d4-7bccfdf52990)

_"Heatmap" of individual GPS data. We can clearly see that the skiers all take roughly the same path (on the left of the image), before diverging, then converging again (on the right)._

## Snapping

As we are working on a network, it should be forbidden to attach two segments to the same vertex, except at their endpoints. This constraint is integrated into the snapping tool.

* Project > Snapping Option

* Choose Advanced Configuration from the dropdown menu to the right of the magnet. Choose as Type: Line Endpoints; as Tolerance: 20; as Units: meters

![snap_options](https://github.com/user-attachments/assets/2ef7245c-1591-4397-b2ce-b8fccce75078)

_Snapping option, with the correct settings_

This also makes it easy to find the point to connect when reaching the arrival point or a crossing point.

![snap1](https://github.com/user-attachments/assets/16418e12-bd55-44b5-9af8-f1c8dd2c91b0)

_While a point is nearby, Snapping cannot be done._

![snap2](https://github.com/user-attachments/assets/e9e3afcd-359e-4204-b239-c559aaf03161)

_Since it's the last point of the segment, Snapping works_

The Snapping icon is now a triangle.

## Smoothing

_If you have loaded the styles present in Routes/Styles/, you have already activated the smoothing option._

### a. Interest of Smoothing

To make segments easier to work with, it can be smart to work with the Smooth option. This allows for a line between two points, but a curve between three.

![smooth1](https://github.com/user-attachments/assets/fc9c3fce-c231-4bd3-9fa7-c815d4774874) ![smooth2](https://github.com/user-attachments/assets/d82dc162-3ede-4282-9524-19a5e25faa15)

_Three points without smooth_   |   _Three points with smooth_

This can be applied to existing segments. Be careful, if your tracks contained few points, the new line may deviate significantly from the old one.

![smooth3](https://github.com/user-attachments/assets/76b3a6f7-d925-465e-9c71-c66a4696de35)

_Offset between the smooth line and the points._

When working directly with smooth lines, we no longer need to worry about points. Only the lines interest us.

### b. Activation

* Right-Click on the Segments layer > Properties > Symbology

* Under the Single Symbol tab, choose Simple Line.

* In the Symbol layer type dropdown menu, choose Geometry Generator

* In the Geometry type dropdown menu, choose LineString / MultiLineString

Enter the expression:

`smooth($geometry,4)`

![smooth_config](https://github.com/user-attachments/assets/8b6afa36-ecd2-41f5-a8cb-e072e296f531)

_What needs to be entered to activate the smoothline option_

Then enter in Simple Line under Geometry Generator the color and size of your segments.

### c. Export the result

Now the segments are smooth lines. But this is just symbology. For your segments to be actually as they appear:

* Toolbox > Vector geometry > Smooth

* You need to enter under Iterations: 4, which corresponds to the 4 we entered in the Geometry Generator formula.

* Run

![smooth_toolbox](https://github.com/user-attachments/assets/f7e756a6-5ca9-4678-8c8e-bbc710573afb)

_The smooth algorithm of Qgis._

The Smoothlines we work with correspond exactly to the output file of the Qgis Smooth algorithm.

![smooth_symbology](https://github.com/user-attachments/assets/6c4f932f-50ee-4eac-b2a8-0f8aacdfa0fc) ![smooth_export](https://github.com/user-attachments/assets/2477ceb1-04c6-4dbe-afee-dfba20a94ed2)

_View of segments with the Geometry_ | _View of segments after the Smooth Generator algorithm_

### d. Simplification

If a smaller file is needed, it's always possible, after running this algorithm, to run the one called Simplify

![smooth_simplify](https://github.com/user-attachments/assets/8bb69eb3-5177-473f-b496-5d0a77325b33)

_View of segments after running the Smooth algorithm and the Simplify algorithm (Simplification method: Distance (Douglas-Peucker), Tolerance: 1 meter)._

## [Errors](https://github.com/UlysselaGlisse/Itineraires/wiki/Installation#erreurs)
