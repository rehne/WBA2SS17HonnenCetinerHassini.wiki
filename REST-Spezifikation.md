| Methode | Ressource | Semantik | Content-Type(res) | Content-Type(req) | HTTP-Statuscode - erfolgreich | HTTP-Statuscode - nicht erfolgreich |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| GET | /user/{userID} | Profil eines anderen Benutzers anzeigen | application/json, text/plain|  | 200 OK | 404 Not Found, 406 Not Acceptable |
| GET | /user | Zeige Liste aller User | application/json |  | 200 OK |  404 Not Found, 406 Not Acceptable |
| PUT | /user/{userID} | neue Daten im Profil speichern |  | application/json, text/plain| 200 OK | 404 Not Found |
| DELETE | /user/{userID} | Benutzerprofil löschen |  | application/json, text/plain| 204 NO CONTENT | 404 Not Found |
| POST | /user | Neues Benutzerprofil erstellen |  | application/json | 201 CREATED | 406 Not Acceptable |
| POST | /offers | Erstelle neue Offer mit eingegebenen Daten |  | application/json | 201 CREATED | 406 Not Acceptable |
| GET | /offers | Zeige Liste aller Offers | application/json |  | 200 OK |  404 Not Found, 406 Not Acceptable |
| GET | /offers/{offerID} | Zeige eine bestimmte Offer an | application/json, text/plain |  | 200 OK |  404 Not Found, 406 Not Acceptable |
| PUT | /offers/{offerID} | Eine Offer bearbeiten |  | application/json, text/plain | 200 OK | 404 Not Found |
| DELETE | /offers/{offerID} | Eine Offer löschen |  | application/json, text/plain | 204 NO CONTENT | 404 Not Found, 406 Not Acceptable |
| GET | /offers?category={category} | Zeige alle Offer einer bestimmten Kategorie an | application/json, text/plain |  | 200 OK |  404 Not Found, 406 Not Acceptable |