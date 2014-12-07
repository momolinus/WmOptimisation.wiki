## Dezember 2014

Der Optimierungs-Algorithmus "area gurad (0.00073)" wurde [veröffentlicht](https://github.com/momolinus/WmOptimisation/wiki/Ergebnis-v1.0,-November-2014).

## Mai 2013

ein Code-Skelett für eine Optimierung der Changeset-Generieung ist implementiert

## April 2013
Mittels Java-Programme sind die Changesets für jeden OSM-User downloadbar. Dafür wird die OSM-API v0.6 verwendet.
### Vergleich menschlicher User versus wheelchair_visitor
Die Changesets der Jahre 2010 bis 2012 wurden für die User roald-linus und wheelchair_visitor runter geladen und verglichen:

|        | roald-linus | wheelchair_visitor  | Vielfaches von roald-linus
| ------------- |-------------:| -----:|-----:|
| Anzahl Changesets | 115| 3082 | 27 x |
| maximal Fläche, in °*° | 3,864e-02      |   37850,00 | 979555 x |
| Median der Flächen > 0, in °*°| 4,250e-06      | 54,93 |12924706 x |

Die Bereiche, die der wheelchair_visitor also in einem Changeset verändert, sind also im Median 12924706 mal größer, als die Bereiche die der menschliche User roald-linus in den gleichen Jahren bearbeitet.