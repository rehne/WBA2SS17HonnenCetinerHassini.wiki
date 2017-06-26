| Methode | Ressource | Semantik | Content-Type(res) | Content-Type(req) | HTTP-Statuscode - erfolgreich | HTTP-Statuscode - nicht erfolgreich |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| GET | /user/{userID} | Profil eines anderen Benutzers anzeigen | application/json |  | 200 OK | |
| GET | /user | Zeige Liste aller User | application/json |  | 200 OK | |
| PUT | /user/{userID} | neue Daten im Profil speichern |  | application/json | 200 OK | |
| DELETE | /user/{userID} | Benutzerprofil löschen |  | application/json | 204 NO CONTENT | |
| POST | /user | Neues Benutzerprofil erstellen |  | application/json | 201 CREATED | |
| POST | /offers | Erstelle neue Offer mit eingegebenen Daten |  | application/json | 201 CREATED | |
| GET | /offers | Zeige Liste aller Offers | application/json |  | 200 OK | |
| GET | /offers/{offerID} | Zeige eine bestimmte Offer an | application/json |  | 200 OK | |
| PUT | /offers/{offerID} | Eine Offer bearbeiten |  | application/json | 200 OK | |
| DELETE | /offers/{offerID} | Eine Offer löschen |  | application/json | 204 NO CONTENT | |
| GET | /offers?category={category} | Zeige alle Offer einer bestimmten Kategorie an | application/json |  | 200 OK | |