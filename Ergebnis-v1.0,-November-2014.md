# Untersuchte Datensätze

* alle Changesets des Users wheelchair_visitor aus dem Jahr 2010
* alle Changesets des Users roald-linus aus dem Jahr 2011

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