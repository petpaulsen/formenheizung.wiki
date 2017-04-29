# Raspberry Pi #

Die Anschlüsse sind in zwei Gruppen aufgeteilt:
* Anschlüsse 1 - 3 Temperatursensoren
* Anschlüsse 7 - 8 Relais

[[images/raspberry-pinout.png]]

| Anschlussnummer | Beschreibung |
| --------------- | ------------ |
| 1 | Versorgungsspannung (3,3 V) Temperatursensoren |
| 2 | Masse Temperatursensoren |
| 3 | Datenleitung Temperatursensoren |
| 4 | Ungenutzt |
| 5 | Ungenutzt |
| 6 | Ungenutzt |
| 7 | Masse Relais |
| 8 | Ansteuerung Relais |

# Temperatursensor #

Die Temperatursensoren werden direkt an den entsprechenden Kontakt am Raspberry Pi angeschlossen.
Sollen mehrere Temperatursensoren angeschlossen werden, so werden alle Versorgungs-, Masse- und Datenleitungen jeweils miteinander verbunden. Eine Datenleitung bedient also mehrere Temperatursensoren.

[[images/ds18b20-pinout.png]]

| Anschlussnummer | Beschreibung | Kabelfarbe |
| --------------- | ------------ | ---------- |
| 1 | Versorgungsspannung (3,3 V) Temperatursensoren | blau |
| 2 | Masse Temperatursensoren | braun |
| 3 | Datenleitung Temperatursensoren | gelb-grün |