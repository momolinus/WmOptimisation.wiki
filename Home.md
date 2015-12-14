## Projektbeschreibung
Die [Wheelmap](http://wheelmap.org) ermöglicht es jedem, den [wheelchair tag](http://wiki.openstreetmap.org/wiki/DE:Key:wheelchair) in der OpenStreetMap (OSM) zu bearbeiten. Eine Bearbeitung muss in einem Changeset gespeichert werden, um sie in der OpenStreetMap-Datenbank speichern zu können. Ein solches Changeset fasst mehrere Änderungen zusammen und speichert den geografischen Bereich aller dieser Änderungen als Fläche.

In der aktuellen Version der Wheelmap-API entstehen Changesets mit Flächen-Größen, die mehrere Kontinente umfassen können. Andere OSM-Mapper, die Änderungen in ihren Umgebungen beobachten, werden dadurch gestört (siehe https://github.com/sozialhelden/wheelmap/issues/29).

### Ziele des Projekts
Es soll ein Algorithmus gefunden werden, mit dem die Wheelmap kleinere Changesets erzeugt.

bisherige Ideen:
* man könnte den Suchbereich für das Changeset schrittweise vergrößern
* Changesets räumlich zusammenhängend
* wenig Changesets gleichzeitig offen
* geringst mögliche Anzahl von Changesets

# Ergebnisse

## Flächen-Wächter-Algorithmus

![Programmablaufplan des Flächen-Wächter-Algorithmus](https://raw.githubusercontent.com/momolinus/WmOptimisation/v2.2-doku/Wheelmap%20Optimisation/ressources/Programmablaufplan.png)