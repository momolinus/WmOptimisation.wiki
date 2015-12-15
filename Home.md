_(Seite ist in Arbeit)_

# Projektbeschreibung

Diese Dokument beschreibt einen Algorithmus, der das Speichern von Änderungen, die [Wheelmap](http://wheelmap.org)-Benutzer machen, so verbessern soll, dass dieses Änderungen in einem kleineren geographischen Bereich zusammengefasst werden, als es bisher beim Speichern der Änderungen geschieht.
Um dieses Dokument gut verstehen zu können, ist es vorteilhaft, wenn man die Wheelmap und OpenStreetMap kennt und mit grundlegenden Informatik-Themen, wie beispielsweise Programmablaufpläne oder einer Programmiersprache, vertraut ist.

Die [Wheelmap](http://wheelmap.org) ermöglicht es jedem, den [wheelchair tag](http://wiki.openstreetmap.org/wiki/DE:Key:wheelchair) in der OpenStreetMap (OSM) zu bearbeiten. Eine Bearbeitung muss in einem Changeset gespeichert werden, um sie in der OpenStreetMap-Datenbank speichern zu können. Ein solches Changeset fasst mehrere Änderungen zusammen und speichert den geografischen Bereich aller dieser Änderungen als Fläche.

## Ausgangssituation

Zur Zeit (2015) kann jeder1 mit der Wheelmap Ort so markieren, dass erkennbar ist, ob und wie diese Orte für Rollstuhlfahrer geeignet sind2. Diese Markierungen werden als Änderungen in der OSM-Datenbank (OpenStreetMap-Datenbank) gespeichert. Die Speicherung dieser Markierung in der OSM-Datenbank übernimmt das „Wheelmap-Backend“. Dazu fordert es von dem OSM-Server ein „Changeset“ an. Ein Changeset dient dem OSM-Server als Zusammenfassung von mehreren Änderung.

Der OSM-Server speichert nur eine eingeschränkte Menge von Änderungen in einem Changeset. Zusätzlich verwendet der OSM-Server ein Changeset auch nur eine bestimmte Zeit lang. Sobald er ein Changeset nicht mehr verwenden kann, „schließt“ er dieses und gibt dem Wheelmap-Backend ein neues Changeset, sobald das Wheelmap-Backend danach fragt.
Ein Merkmal eines Changesets ist seine geografische Größe. Diese ergibt sich aus den Änderungen, die ein Changeset enthält. Die geografische Größe eine Changesets schließt alle Änderungen ein. Wenn ein Changeset beispielsweise ein Änderung aus Berlin und eine Änderung aus Johannesburg (Südafrika) enthält, dann ist das Changeset in Nord-Süd-Richtung so lang, wie der Abstand zwischen Berlin und Johannesburg beträgt.

Besonders diese großen Changesets stören Mitglieder der OSM-Community (Mapper). Manche Mitglieder überwachen den gegografischen Bereich, in dem sie bevorzugt arbeiten (mappen). Man kann Bereiche überwachen, indem man die Changesets inspiziert, die in dem Bereich liegen – oder ihn schneiden, den man überwachen möchte. Durch das oben beschriebene Changeset mit Änderungen aus Berlin und Johannesburg, bekommt ein Mapper, der in Dresden einen Bereich überwacht den Eindruck, dass in „seinem“ Bereich eine Änderung stattgefundene hat, obwohl die Änderungen nur in Berlin und Johannesburg stattgefunden haben. Der Mapper aus Dresden sucht erst mal ein Zeit lang erfolglos die Änderung, bevor er merkt, dass sie von der Wheelmap kommen.

Diese großen Changeset einstehen, weil weder der OSM-Server noch das Wheelmap-Backend darauf achten, die Changesets klein zu halten. Das soll sich nun ändern, indem das Wheelmap-Backend Changesets so verwendet, dass ihre geografische Größe klein bleibt. Dies soll funktionieren, indem das Wheelmap-Backend eine „Flächen-Wächter-Algorithmus“ implementiert, der in den folgenden Kapitel detailliert beschrieben ist.
In der aktuellen Version der Wheelmap-API entstehen Changesets mit Flächen-Größen, die mehrere Kontinente umfassen können. Andere OSM-Mapper, die Änderungen in ihren Umgebungen beobachten, werden dadurch gestört (siehe https://github.com/sozialhelden/wheelmap/issues/29).

# Ziele des Projekts

Es soll ein Algorithmus gefunden werden, mit dem die Wheelmap kleinere Changesets erzeugt.

bisherige Ideen:
* man könnte den Suchbereich für das Changeset schrittweise vergrößern
* Changesets räumlich zusammenhängend
* wenig Changesets gleichzeitig offen
* geringst mögliche Anzahl von Changesets

# Ergebnisse

## Auswertung

Betrachtet werden nur die Changesets, die eine Fläche > 0 haben, da es bei diesem Optimierungs-Projekt darum, die Fläche der Changesets zu verringern.

| | original wheelchair_visitor | optimiert mit Kantenlänge 0.00146°| optimiert mit Kantenlänge 0.0073° | optimiert mit Kantenlänge 0.0365° |
|:--- | ---:| ---:| ---:| ---:|
| Anzahl Changesets | 257 | 2932 | 2618 | 1880 |
| durchschnittliche Fläche der Changesets | 4.798549e+02 | 4.649216e-07 | 1.172182e-05 |  0.0001408914 |
| durchschnittliche Anzahl von Changes pro Changeset | 49.2 | 2.9 | 4.5 | 6.8 |

## Flächen-Wächter-Algorithmus

![Programmablaufplan des Flächen-Wächter-Algorithmus](https://raw.githubusercontent.com/momolinus/WmOptimisation/v2.2-doku/Wheelmap%20Optimisation/ressources/Programmablaufplan.png)

Zu einem „unbestimmten“ Zeitpunkt (1) wird die Wheelmap – also das Wheelmap-Backend – gestartet.

## Die geografische Größe eines Changesets
Es genügt nicht, dass die (geografische) Fläche eines Changesets klein bleibt. Dann könnte es nämlich Flächen geben, die entweder extrem breit oder extrem hoch sind. Diese Flächen würde wieder riesige Gebiete einschließen und so die Mapper stören.

Damit ein Changeset klein bleibt, muss geprüft werden, wie groß die größte Kante der Changeset-Fläche wird, wenn man eine neue Änderung hinzufügen würde.