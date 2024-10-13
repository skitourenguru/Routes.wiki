### Ce wiki est aussi disponible en [:uk: anglais](https://github.com/skitourenguru/Routes/wiki/home-en) et en [:de: allemand](https://github.com/skitourenguru/Routes/wiki/Home-de)


Ce wiki a pour fonction de présenter une procédure développée afin de numériser un réseau d'itinéraires de ski de randonnée.
Il est disponible en français, en anglais et en allemand (traduction automatique).

## Ce que cette procédure permet :


* Mettre à jour une composition de segments (un itinéraire, donc), lorsque l'un de ses segments est scindé en deux.

[split.webm](https://github.com/user-attachments/assets/87af9ce8-4001-4921-b9a0-393fbf984a69)


* Mettre à jour une composition de segments, lorsque des segments la composant sont fusionnés.

[join.webm](https://github.com/user-attachments/assets/4bf377f2-e872-4fe1-8e26-f74653cba57b)


* Montrer les erreur de compositions à la volée :
1.   Quand un segment est mal accroché

[erreur1.webm](https://github.com/user-attachments/assets/945377dd-2961-43ff-9bcd-8f7b81c7119d)


2.   Quand un itinéraire est mal composé.

[erreur2.webm](https://github.com/user-attachments/assets/b1d56e95-90cd-4a1c-a334-eb33e535fb9f)


## Objectifs

Nous nous sommes servis de PostgreSQL pour parvenir à ce résultat, notamment pour l'usage de ses déclencheurs, permettant de lancer une action (en l'occurence une requête SQL) en fonction d'un événement.

_Par exemple : l'itinéraire A vers B est composé des segments 1,2 et 3. Si le segment 2 est coupé, il sera divisé en un segment 2 et un segment 4 (le prochain numéro disponible). La composition de notre itinéraire A vers B sera dès lors 1,2,4 et 3._

## Installation

Pour procéder à l'installation et à la configuration, cliquer [là](https://github.com/skitourenguru/Routes/wiki/Installation) ou sur l'onglet installation.
