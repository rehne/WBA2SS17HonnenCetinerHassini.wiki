# Analyse ausgewählter Web-Services


## Datenverwaltung

### MongoDB
 
**Ziel:** Speicherung und Verteilung von Daten

**Bereitstellung folgender Daten:** Eigene Datenmengen 

**Bereitgestellte Funktionen:** Generelle Datenverwaltung ,Objekte hinzufügen/anzeigen/verschieben/löschen), Erweiterte Sicherheit (z.B. Kerberos Unterstützung), Speicherung großer Dateien mit GridFS
 
**Zugrundeliegendes Datenmodell:** NoSQL


## Karten

### OpenLayers API

**Ziel:** individuelle Karte mit Markierung vorhandener auszuleihende Gegenstände

**Bereitstellung folgender Daten:** dynamische Karte mit Einträgen der zu leihenden Gegenstände am jeweiligen Ort.

**Bereitstellung folgender Funktionen:** Gegenstände in meiner Nähe; Nach Angabe des Ortes, Landes o.Ä.: Welche Gegenstände sind verfügbar. User können den Eintrag auf der Karte anklicken und sich dann eintragen, um anzufragen, den Gegenstand auszuleihen.

**Zugrundeliegendes Datenmodell:** Schemata für JSON dokumentiert in: http://openlayers.org/en/latest/apidoc/

## Kalender

### 30 Boxes API

**Ziel:** individueller Kalender für jeden Gegenstand

**Bereitstellung folgender Daten:** aller Einträge verschiedene User über ein Gegenstand

**Bereitgestellte Funktionen:** Verleih-Zeitraum-Planer; zeigt an welchen Tagen der Gegenstand verliehen bzw. zu Verfügung steht; User können sich in freien Tagen eintragen und den Gegenstand so reservieren bzw ausleihen; Individuell für jeden Gegenstand

**Zugrundeliegendes Datenmodell:** Schemata für XML jeweils dokumentiert (http://30boxes.com/api)


