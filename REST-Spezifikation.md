| Methode | Ressource | Semantik | Content-Type(res) | Content-Type(req) |
| ----- | ----- | ----- | ----- | ----- |
| GET | /user/{userID} | Profil eines anderen Benutzers anzeigen | application/json |  |
| PUT | /user/{userID} | neue Daten im Profil speichern |  | application/json |
| DELETE | /user/{profileID} | Benutzerprofil löschen |  | application/json |
| POST| /user | Neues Benutzerprofil erstellen| application/json|  |
| GET | /user/{userID}/offers | Übersicht von eigenen Offers | application/json |  |
| POST| /offers | Erstelle neue Offer mit eingegebenen Daten |  | application/json |
| GET | /offers | Zeige Liste aller Offers | application/json |  |
| GET | /offers/{offerID} | Zeige eine bestimmte Offer an | application/json |  |
| PUT | /offers/{offerID} | Owner: Bearbeite eine Offer wenn man der Owner dieser Offer ist & Bestätige Anfrage. Andere User: Request an Offer stellen |  | application/json |
| DELETE | /offers/{offerID} | Lösche eine Offer wenn man der Owner dieser Offer ist |  | application/json |