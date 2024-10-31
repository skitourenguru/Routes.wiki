### This wiki is also available in [:fr: French](https://github.com/skitourenguru/Routes/wiki/home-fr) and [:de: German](https://github.com/skitourenguru/Routes/wiki/Home-de)


This wiki aims to present a procedure developed to digitize a network of ski touring routes.
It is available in French, English, and German (machine translation).

_Vocabulary note: a **segment** is the smallest part of a network: a vector with a unique identifier;
a **composition** is the sum of several segments, which can have multiple attributes (name, start name, end name, etc.), but must have at least a unique identifier and the list of segments that compose it. In our case, a composition is a route, but in a road network, for example, a composition would be road number such and such;
a **network** is the generic term covering all segments and compositions._

## What this procedure allows:


* Update a composition of segments (a route, therefore), when one of its segments is split in two.

[split.webm](https://github.com/user-attachments/assets/87af9ce8-4001-4921-b9a0-393fbf984a69)


* Update a composition of segments, when segments composing it are merged.

[join.webm](https://github.com/user-attachments/assets/4bf377f2-e872-4fe1-8e26-f74653cba57b)


* Show composition errors on the fly:
1.   When a segment is poorly connected

[error1.webm](https://github.com/user-attachments/assets/945377dd-2961-43ff-9bcd-8f7b81c7119d)


2.   When a route is poorly composed.

[error2.webm](https://github.com/user-attachments/assets/b1d56e95-90cd-4a1c-a334-eb33e535fb9f)


## Objectives

To our knowledge, there is no simple, rational, and common procedure for digitizing a geographical network (water, road, etc.) that meets these few requirements:


* Draw each geographical object only once (it has been customary, to create a new route, to have to copy the beginning of another, which is tedious and prone to errors);
* Create a composition in the GIS software (it has been tried to enter compositions in a spreadsheet, and create routes afterwards, which in addition to causing terrible headaches, allowed many errors to pass and did not allow associating a fixed identifier with a composition);
* Be able to visualize a composition directly in the GIS software (with the method described above, only segments were visible);
* Have simple vectors as a result (Linestring, i.e., a sequence of coordinates) and not complex objects (Multilinestrings, i.e., several vectors - point or polygon - associated in the same geographical object).

## The proposed solution

To meet these requirements, we have built a method based on PostgreSQL and its geographical extension PostGIS, which happens to be perfectly integrated with QGIS.
This choice is based on the possibility offered by PostgreSQL to trigger actions based on an event (a trigger in English).

Example: _Route A to B is composed of segments 1, 2, 3. If segment 3 is cut - to add a new route - it is separated into two segments: 3 and a new one automatically taking the last available identifier (here 4).
Triggers allow here to automatically update the composition of our route A to B by adding the new segment created after the split of segment 3. The new composition will therefore be 1,2,3,4._

## Installation

To proceed with installation and configuration, click [here](https://github.com/skitourenguru/Routes/wiki/Installation-en-win) or on the installation tab.
