# Anforderungen - SRP Analyse

### Dienstgeber

- Der Dienstgeber stellt die User-Datenbank zur Verfügung
- Der Dienstgeber stellt die Leih- und Verleihangebote zur Verfügung
- Der Dienstgeber stellt den Status über Leih- und Verleihangebote zur Verfügung
- Der Dienstgeber verwaltet, bearbeitet und stellt die Gegenstand-Datenbank zur Verfügung
- Der Dienstgeber verwaltet Standorte der Besitzer der verschiedenen Gegenstände

### Dienstnutzer

- Der Dienstnutzer filtert Einträge aus der Datenbank, die ihm vom Dienstgeber bereitgestellt werden ( nach Kategorie und nach Standort )
- Der Dienstnutzer gibt eine Liste von ausgeliehenen Offers eines Users aus
- Der Dienstnutzer benutzt die GoogleMaps API, um dem Standort von Benutzer und Gegenständen und um Angebote in einem fest eingestellten Umkreis anzuzeigen
- Der Dienstnutzer stellt die Möglichkeit zur Verfügung allgemein und in bestimmten Kategorien nach Angeboten suchen und die angezeigte Liste sortieren zu können
- Der Dienstnutzer stellt die Möglichkeit zur Verfügung Topics / Kategorien zu abonnieren und benachrichtigt den User über Änderungen
- Der Dienstnutzer übermittelt die Standortdaten vom Kartendienst zum Dienstgeber