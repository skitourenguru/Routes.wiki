### This wiki is also available in [:uk: English](https://github.com/UlysselaGlisse/Itineraires/wiki/home-en) and in [:de: German](https://github.com/UlysselaGlisse/Itineraires/wiki/Home-de)

This wiki aims to present a procedure developed to digitize a network of ski touring routes.
It is available in French, English, and German (automatic translation).

## What this procedure allows:

* Update a composition of segments (a route, therefore), when one of its segments is split into two.

[split.webm](https://github.com/user-attachments/assets/917b11cb-e0ad-4502-ba40-323b5bbaac69)

* Update a composition of segments when the segments composing it are merged.

[join.webm](https://github.com/user-attachments/assets/5b44ffcd-9405-4472-9c39-3ecafec94bba)

* Show composition errors on the fly:
  1. When a segment is incorrectly attached

  [erreur1.webm](https://github.com/user-attachments/assets/6c374e42-a09a-4fb6-b094-84b3246f7fd7)

  2. When a route is incorrectly composed.

  [erreur2.webm](https://github.com/user-attachments/assets/c02110f7-c47f-45a0-9339-7a763ac42c2c)

## Objectives

We used PostgreSQL to achieve this result, particularly for the use of its triggers, which allow launching an action (in this case, an SQL query) based on an event.

_For example: The route from A to B is composed of segments 1, 2, and 3. If segment 2 is cut, it will be divided into segment 2 and segment 4 (the next available number). The composition of our route from A to B will then be 1, 2, 4, and 3._

## Installation

To proceed with the installation and configuration, click [here](https://github.com/UlysselaGlisse/Itineraires/wiki/Installation) or on the installation tab.
