# Anforderungen - SRP Analyse

### Dienstgeber

- Der Dienstgeber stellt die User-Datenbank zur Verfügung
- Der Dienstgeber stellt die Leih- und Verleihangebote zur Verfügung
- Der Dienstgeber stellt den Status über Leih- und Verleihangebote zur Verfügung
- Der Dienstgeber verwaltet, bearbeitet und stellt die Gegenstand-Datenbank zur Verfügung
- Der Dienstgeber verwaltet Standorte der Besitzer der verschiedenen Gegenstände




### Dienstnutzer

- Der Dienstnutzer verwaltet eine „Wunschliste“ jedes Nutzers und benachrichtigt diesen, wenn der Gegenstand zur Verfügung steht
- Der Dienstnutzer filtert Einträge aus der Datenbank, die ihm vom Dienstgeber bereitgestellt werden
- Der Dienstnutzer benutzt die GoogleMaps API, um dem Benutzer zu zeigen, wo der Gegenstand abzuholen ist
- Der Dienstnutzer sucht und sortiert nach bestimmten Angeboten
- Der Dienstnutzer legt eine „Wunschliste“ mit Gegenständen an, die er ausleihen möchte, aber die zurzeit nicht zur Verfügung stehen
- Der Dienstnutzer übermittelt die Standortdaten vom Kartendienst zum Dienstgeber 
