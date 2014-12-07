# Untersuchte Datensätze

* alle Changesets (Anzahl = 1298) des Users wheelchair_visitor aus dem Jahr 2010
* alle Changesets (Anzahl = 52) des Users roald-linus aus dem Jahr 2011

# Untersuchte Optimierungs-Algorithmen

Die Algorithmen "simple" und "minimize area (1)" werden nicht weiter beschrieben, da "minimize area (1)" nur sehr geringe Verbesserungen brachte und "simple" lediglich den Algorithmus nachstellt, den die Wheelmap bisher benutzt.

## Algorithmus "area guard (0.0073)"

Dieser Algorithmus erzeugt Changesets nach folgender Regel:

**Wenn** das Changeset mit dem (neuen) Change **größer als 0.0073 °x° ist**, **dann erzeuge ein neues Changeset** und verwende ab sofort dieses

## Ergebnisse für "area guard (0.0073)"

Betrachtet werden nur die Changesets, die mehr als 1 Change haben. Changesets, die 1 oder weniger Changes haben, haben keine Ausdehnung (oder Fläche). Bei diesem Optimierungs-Projekt geht es aber darum, die Fläche der Changesets zu verringern.

| | original wheelchair_visitor | optimiert mit "area guard (0.0073)" |
|:--- | ---:| ---:|
| Anzahl Changesets | 258 | 2642 |
| durchschnittliche Fläche der Changesets | 4.798549e+02 | 8.40789e-06 |
| durchschnittliche Anzahl von Changes pro Changeset | 49.2 | 3.9 |
# Beschreibung der Changesets

Mit der Methode org.athmis.wmoptimisation.analyse.InspectChangeSets.contentToTable(..) lassen sich zip-Dateien, die Changesets und deren geänderte Ways und NOdes enthalten, in Tabellen umwandeln. Dies Tabellen wurden mit dem Statistik-Programm R untersucht.

| User (Jahr) | Anzahl Changesets | Anzahl Changeset mit nur einer Änderung | in % | Durchschnitt der Flächen (>0) in °x° |
|:--- | ---:| ---:| ---:| ---:|
| wheelchair_visitor | 1298 | 1041 | 80,2 % | 9.537948e+01 |
| roald-linus (2011) | 52 | 11 | 21,2 % | 9.947330e-05 |



# Speichern der Changesets

Changeset werden mit der Klasse org.athmis.wmoptimisation.fetch_changesets.FetchingChangeSetsToolbox gespeichert.

Zuerst werden die Changesets mit der Methode FetchingChangeSetsToolbox.fetchChanges(..) abgefragt, danach werden die geänderten Ways und Nodes der Changesets mit der Methode FetchingChangeSetsToolbox.storeWithContent(..) abgefragt und in einer zip-Datei gespeichert.

## Struktur der zip-Datei

Changesets werden in xml-Dateien gespeichert, die als Namen die id des Changesets haben, z.B. 728314.xml

Die geänderten Ways und Nodes eines Changesets werden in einer xml-Datei gespeichert, die als Namen die id des Changesets haben und als Namens-Suffix "_content", z.B. 728314_content.xml