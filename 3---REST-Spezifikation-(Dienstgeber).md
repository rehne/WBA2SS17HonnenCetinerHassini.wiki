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
Alternativ zu unserer Implementierung, hätte man die Offers auch als sub-ressource von Users wählen können.
Stattdessen beschränken wir uns auf 2 Ressourcen, auf die, die jeweiligen Requests ausgeführt werden. USERS und OFFERS.
Wir haben uns bewusst dafür entschieden, die Offer als getrennte Ressource zu handhaben anstatt diese als Eigenschaft bzw. Unterkategorie von Users zu behandeln, damit eine sinnvolle Hypermedia Kommunikation zwischen unseren Ressourcen statt finden kann.
Außerdem halten wir das System, durch die Nutzung von nur zwei Hauptressourcen, so einfach wie möglich. 
Die Wahl der HTTP Status-Codes haben wir bewusst minimal gehalten. Wir hätten natürlich auf spezifische Fälle, mit spezifischeren Status-Codes reagieren können, jedoch haben wir dies als nicht nötig angesehen.

Eine weitere Alternative wäre gewesen, Categories als Ressource zu benutzen und die Offers in der database.json gewissen Categories zu zuordnen. Jedoch empfanden wir es als angenehmer, die Ressourcenzahl so minimal wie möglich zu halten, und die Categories als weitere Eigenschaft von Offers zu bestimmen. Jedoch wäre bei dieser Alternative das Zugreifen und Ausgeben von Offers die einer bestimmten Category angehören, definitiv leichter zu implementieren. 