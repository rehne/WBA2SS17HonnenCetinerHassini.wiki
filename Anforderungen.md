# Anforderungen - SRP Analyse

### Dienstgeber

- Der Dienstgeber stellt die User-Datenbank zur Verfügung
- Der Dienstgeber stellt die Leih- und Verleihangebote zur Verfügung
- Der Dienstgeber stellt den Status über Leih- und Verleihangebote zur Verfügung

### Dienstnutzer

- Der Dienstnutzer filtert Einträge aus der Datenbank, die ihm vom Dienstgeber bereitgestellt werden.
- Der Dienstnutzer benutzt eine Kalender API, um dem Benutzer zu zeigen, in welchem Zeitraum eine Ausleihe möglich ist.
- Der Dienstnutzer benutzt die OpenStreetMap API, um dem Benutzer zu zeigen, wo der Gegenstand abzuholen ist.