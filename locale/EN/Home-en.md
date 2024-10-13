### This wiki is also available in [:uk: English](https://github.com/skitourenguru/Routes/wiki/home-en) and in [:de: German](https://github.com/skitourenguru/Routes/wiki/Home-de)

This wiki aims to present a procedure developed to digitize a network of ski touring routes.
It is available in French, English, and German (automatic translation).

## What this procedure allows:

* Update a composition of segments (a route, therefore), when one of its segments is split into two.

[split.webm](https://github.com/user-attachments/assets/87af9ce8-4001-4921-b9a0-393fbf984a69)

* Update a composition of segments when the segments composing it are merged.

[join.webm](https://github.com/user-attachments/assets/4bf377f2-e872-4fe1-8e26-f74653cba57b)

* Show composition errors on the fly:
  1. When a segment is incorrectly attached

  [erreur1.webm](https://github.com/user-attachments/assets/945377dd-2961-43ff-9bcd-8f7b81c7119d)

  2. When a route is incorrectly composed.

  [erreur2.webm](https://github.com/user-attachments/assets/b1d56e95-90cd-4a1c-a334-eb33e535fb9f)

## Objectives

We used PostgreSQL to achieve this result, particularly for the use of its triggers, which allow launching an action (in this case, an SQL query) based on an event.

_For example: The route from A to B is composed of segments 1, 2, and 3. If segment 2 is cut, it will be divided into segment 2 and segment 4 (the next available number). The composition of our route from A to B will then be 1, 2, 4, and 3._

## Installation

To proceed with the installation and configuration, click [here](https://github.com/skitourenguru/Routes/wiki/Installation) or on the installation tab.
