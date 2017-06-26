| Methode | Ressource | Semantik | Content-Type(res) | Content-Type(req) | HTTP-Statuscode - erfolgreich | HTTP-Statuscode - nicht erfolgreich |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| GET | /user/{userID} | Profil eines anderen Benutzers anzeigen | application/json |  | 200 OK | 404 Not Found |
| GET | /user | Zeige Liste aller User | application/json |  | 200 OK |  404 Not Found |
| PUT | /user/{userID} | neue Daten im Profil speichern |  | application/json | 200 OK | 404 Not Found |
| DELETE | /user/{userID} | Benutzerprofil löschen |  | application/json | 204 NO CONTENT | 404 Not Found |
| POST | /user | Neues Benutzerprofil erstellen |  | application/json | 201 CREATED | |
| POST | /offers | Erstelle neue Offer mit eingegebenen Daten |  | application/json | 201 CREATED | |
| GET | /offers | Zeige Liste aller Offers | application/json |  | 200 OK |  404 Not Found |
| GET | /offers/{offerID} | Zeige eine bestimmte Offer an | application/json |  | 200 OK |  404 Not Found |
| PUT | /offers/{offerID} | Eine Offer bearbeiten |  | application/json | 200 OK | 404 Not Found |
| DELETE | /offers/{offerID} | Eine Offer löschen |  | application/json | 204 NO CONTENT | 404 Not Found |
| GET | /offers?category={category} | Zeige alle Offer einer bestimmten Kategorie an | application/json |  | 200 OK |  404 Not Found |