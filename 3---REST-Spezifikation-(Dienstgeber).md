| Methode | Ressource | Semantik | Content-Type(res) | Content-Type(req) | HTTP-Statuscode - erfolgreich | HTTP-Statuscode - nicht erfolgreich |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| GET | /user/{userID} | Profil eines Nutzers anzeigen | application/json, text/plain|  | 200 OK |404 Not Found|
| GET | /user | Alle User anzeigen | application/json |  | 200 OK |500 Internal Server Error|
| PUT | /user/{userID} |Profil bearbeiten | text/plain | application/json| 200 OK | 404 Not Found, 406 Not Acceptable |
| DELETE | /user/{userID} | Benutzerprofil löschen | text/plain | | 204 NO CONTENT | 404 Not Found |
| POST | /user | Neues Benutzerprofil erstellen | text/plain | application/json | 201 CREATED | 406 Not Acceptable, 409 Conflict|
| POST | /offers | Neue offer erstellen | text/plain | application/json | 201 CREATED | 406 Not Acceptable |
| GET | /offers | Alle Offer anzeigen | application/json |  | 200 OK |  500 Internal Server Error|
| GET | /offers/{offerID} | Einzelne Offer anzeigen | application/json, text/plain |  | 200 OK |  404 Not Found|
| PUT | /offers/{offerID} | Eine Offer bearbeiten | text/plain | application/json | 200 OK | 404 Not Found, 406 Not Acceptable |
| DELETE | /offers/{offerID} | Eine Offer löschen | text/plain  | | 204 NO CONTENT | 404 Not Found|

Die oben aufgelistete REST Spezifikation für den Dienstgeber erscheint uns als sinnvollste für unser Verleih-System.
Wir beschränken uns auf 2 Ressourcen, auf die, die jeweiligen Requests ausgeführt werden.