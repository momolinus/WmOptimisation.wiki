(Seite in Arbeit)
## Struktogramm für AreaGuard2

```
 ___________________________________________________________
| **Ist das aktuell benutzte Changeset offen?**             |
|-----------------------------------------------------------|
|     ja                      |          nein               |
|-----------------------------------------------------------|
| passt die neue Änderung     | fordere ein neues Changeset |
| in das ChangeSet?           | vom Server an               |
|-----------------------------------------------------------|
| ja        | nein            |                             |
|-----------------------------------------------------------|

```
Betrachtet werden nur die Changesets, die eine Fläche > 0 haben, da es bei diesem Optimierungs-Projekt darum, die Fläche der Changesets zu verringern.

| | original wheelchair_visitor | optimiert mit "area guard (0.0073)" | optimiert mit "area guard2 (0.0073)" |
|:--- | ---:| ---:| ---:|
| Anzahl Changesets | 258 | 2642 | 2528
| durchschnittliche Fläche der Changesets | 4.798549e+02 | 8.40789e-06 |  1.174308e-05 |
| durchschnittliche Anzahl von Changes pro Changeset | 49.2 | 3.9 | 4.5 |