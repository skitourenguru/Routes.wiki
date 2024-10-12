### Dieses Wiki ist auch in [:uk: Englisch](https://github.com/UlysselaGlisse/Itineraires/wiki/home-en) und in [:de: Deutsch](https://github.com/UlysselaGlisse/Itineraires/wiki/Home-de) verfügbar

Dieses Wiki dient dazu, ein Verfahren vorzustellen, das entwickelt wurde, um ein Netzwerk von Skitourenrouten zu digitalisieren.
Es ist auf Französisch, Englisch und Deutsch (automatische Übersetzung) verfügbar.

## Was diese Prozedur ermöglicht:

* Aktualisierung einer Zusammensetzung von Segmenten (eine Route), wenn eines ihrer Segmente in zwei Teile geteilt wird.

[split.webm](https://github.com/user-attachments/assets/917b11cb-e0ad-4502-ba40-323b5bbaac69)

* Aktualisierung einer Zusammensetzung von Segmenten, wenn die sie bildenden Segmente zusammengeführt werden.

[join.webm](https://github.com/user-attachments/assets/5b44ffcd-9405-4472-9c39-3ecafec94bba)

* Anzeige von Zusammensetzungsfehlern in Echtzeit:
  1. Wenn ein Segment falsch angehängt ist

  [erreur1.webm](https://github.com/user-attachments/assets/6c374e42-a09a-4fb6-b094-84b3246f7fd7)

  2. Wenn eine Route falsch zusammengesetzt ist.

  [erreur2.webm](https://github.com/user-attachments/assets/c02110f7-c47f-45a0-9339-7a763ac42c2c)

## Ziele

Wir haben PostgreSQL verwendet, um dieses Ergebnis zu erzielen, insbesondere für die Verwendung seiner Trigger, die eine Aktion (in diesem Fall eine SQL-Abfrage) basierend auf einem Ereignis auslösen können.

_Beispiel: Die Route von A nach B besteht aus den Segmenten 1, 2 und 3. Wenn Segment 2 geteilt wird, wird es in Segment 2 und Segment 4 (die nächste verfügbare Nummer) aufgeteilt. Die Zusammensetzung unserer Route von A nach B wird dann 1, 2, 4 und 3 sein._

## Installation

Um die Installation und Konfiguration durchzuführen, klicken Sie [hier](https://github.com/UlysselaGlisse/Itineraires/wiki/Installation) oder auf den Installations-Tab.
