# Anforderungen - SRP Analyse

### Dienstgeber

- Der Dienstgeber stellt die User-Datenbank zur Verfügung
- Der Dienstgeber stellt die Leih- und Verleihangebote zur Verfügung
- Der Dienstgeber stellt den Status über Leih- und Verleihangebote zur Verfügung
- Der Dienstgeber verwaltet, bearbeitet und stellt die Gegenstand-Datenbank zur Verfügung
- Der Dienstgeber speichert und verwaltet Reservierungen auf Gegenstände
- Der Dienstgeber verwaltet Standorte der Besitzer der verschiedenen Gegenstände
- Der Dienstgeber verwaltet eine „Wunschliste“ jedes Nutzers und benachrichtigt diesen, wenn der Gegenstand zur Verfügung steht
- Der Dienstgeber benachrichtigt den Dienstnutzer rechtzeitig vor Ablauf der Zeit einer Leihe 


### Dienstnutzer

- Der Dienstnutzer filtert Einträge aus der Datenbank, die ihm vom Dienstgeber bereitgestellt werden
- Der Dienstnutzer benutzt eine Kalender API, um dem Benutzer zu zeigen, in welchem Zeitraum eine Ausleihe möglich ist
- Der Dienstnutzer benutzt die OpenStreetMap API, um dem Benutzer zu zeigen, wo der Gegenstand abzuholen ist
- Der Dienstnutzer entfernt und fügt Gegenstände der Gegenstand-Datenbank hinzu
- Der Dienstnutzer verändert aktuellen Status zu jedem eigenen Gegenstand an
- Der Dienstnutzer sucht nach dem gewünschten Gegenstand
- Der Dienstnutzer legt eine „Wunschliste“ mit Gegenständen an, die er ausleihen möchte, aber die zurzeit nicht zur Verfügung stehen
- Der Dienstnutzer kommuniziert mir anderen Dienstnutzern
