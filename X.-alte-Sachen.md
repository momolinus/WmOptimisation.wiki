# Untersuchte Datensätze

* alle Changesets (Anzahl = 1298) des Users wheelchair_visitor aus dem Jahr 2010
* alle Changesets (Anzahl = 52) des Users roald-linus aus dem Jahr 2011

# Untersuchte Optimierungs-Algorithmen

Die Algorithmen "simple" und "minimize area (1)" werden nicht weiter beschrieben, da "minimize area (1)" nur sehr geringe Verbesserungen brachte und "simple" lediglich den Algorithmus nachstellt, den die Wheelmap bisher benutzt.

## Algorithmus "area guard (0.0073)"

Dieser Algorithmus erzeugt Changesets nach folgender Regel:

**Wenn** das Changeset mit dem (neuen) Change **größer als 0.0073 °x° würde**, **dann erzeuge ein neues Changeset** und verwende ab sofort dieses.

## Ergebnisse für "area guard (0.0073)"

Betrachtet werden nur die Changesets, die eine Fläche > 0 haben, da es bei diesem Optimierungs-Projekt darum, die Fläche der Changesets zu verringern.

| | original wheelchair_visitor | optimiert mit "area guard (0.0073)" |
|:--- | ---:| ---:|
| Anzahl Changesets | 258 | 2642 (1)|
| durchschnittliche Fläche der Changesets | 4.798549e+02 | 8.40789e-06 |
| durchschnittliche Anzahl von Changes pro Changeset | 49.2 | 3.9 |

# Zusammenfassung

Der Algorithmus "area guard (0.0073)" reduziert die durchschnittliche Fläche auf etwa 1/60000000 erhöht dabei die Anzahl der Changesets um das 12-fache.

# Schlussfolgerung

Vermutlich könnte man den Algorithmus so verwenden. Ob die erhöhte Anzahl der Changesets akzeptabel ist, muss man diskutieren.

## weitere Simulationen

* Man könnte die Größe der Fläche variieren, die der Algorithmus als Grenze verwendet.
* Man könnten den Algorithmus so modifizieren, dass er offene Changesets speichert und zusätzlich prüft, ob ein neuer Change in offenes Changeset passt, ohne dass festgelegte Fläche überschritten. Bisher schließt der Algorithmus das Changeset, sobald ein neuer Change nicht mehr "reinpasst".

# offene Frage

Kann die Wheelmap selber diesen Algorithmus implementieren, kann sie also was vergleichbares zu der Klasse [AreaGuard](https://github.com/momolinus/WmOptimisation/blob/v1.1/Wheelmap%20Optimisation/src/org/athmis/wmoptimisation/algorithm/areaguard/AreaGuard.java) auf ihrem Server realisieren und dazu die [OSM API v0.6](http://wiki.openstreetmap.org/wiki/API_v0.6) verwenden.

# weitere Beschreibung der Datensätze

| | original wheelchair_visitor | wheelchair_visitor optimiert mit "area guard (0.0073)" | original roald-linus | 
|:--- | ---:| ---:| ---:|
| Anzahl Changesets | 1298 | 5874 | 52 |
| Anzahl Changesets ohne Change | 140 | 0 | 0
| Anzahl Changesets mit 1x Change | 901 | 3136 | 11 |
| Anzahl Changesets mit > 1x Change | 257| 2738 (2) | 41 |

(1),(2) Es kann Changesets geben, die mehr als 1 Change haben, aber deren Fläche trotzdem 0 ist. Innerhalb eines Changesets kann eine Node mehrfach geändert worden sein.

![Boxplots Area](http://marcusbleil.de/m/boxplots.png)

[(Boxplots größer)](http://marcusbleil.de/m/boxplots.png)

## Vergleich menschlicher User versus wheelchair_visitor

Die Changesets der Jahre 2010 bis 2012 wurden für die User roald-linus und wheelchair_visitor runter geladen und verglichen:

|        | roald-linus | wheelchair_visitor  | Vielfaches von roald-linus
| ------------- |-------------:| -----:|-----:|
| Anzahl Changesets | 115| 3082 | 27 x |
| maximal Fläche, in °*° | 3,864e-02      |   37850,00 | 979555 x |
| Median der Flächen > 0, in °*°| 4,250e-06      | 54,93 |12924706 x |

Die Bereiche, die der wheelchair_visitor also in einem Changeset verändert, sind also im Median 12924706 mal größer, als die Bereiche die der menschliche User roald-linus in den gleichen Jahren bearbeitet.
