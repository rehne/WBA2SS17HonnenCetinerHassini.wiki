| Methode | Ressource | Semantik | Content-Type(res) | Content-Type(req) |
| ----- | ----- | ----- | ----- | ----- |
| GET | / | Wenn nicht eingeloggt > Zeige Startseite mit Möglichkeit zum Login oder Registrieren | application/json |  |
| GET | /register | Registrierungsform anzeigen | text/html |  |
| POST | /register | Sende Registrierungsformular und legen neuen Benutzer an |  | application/json |
| GET | /login | Loginform anzeigen | text/html |  |
| POST | /login | Sende Logindaten > Wenn Benutzer vorhanden und Daten korrekt > einloggen |  | application/json |
| GET | /dashboard | Zeige Dashboard mit Offers an | application/json |  |
| GET | /logout | Benutzer ausloggen |  |  |
| GET | /profile | Profil des eingeloggten Benutzers anzeigen | application/json |  |
| GET | /profile/{profileID} | Profil eines anderen Benutzers anzeigen | application/json |  |
| GET | /profile/edit | Form zum Bearbeiten des Profils des eingeloggten Benutzers anzeigen | text/html |  |
| PUT | /profile/edit | neue Daten im Profil speichern |  | application/json |
| DELETE | /profile/edit | Benutzerprofil löschen |  | application/json |
| GET | /profile/offers | Übersicht von eigenen Offers | application/json |  |
| GET | /create | Zeige Formular für eine neue Offer an | text/html |  |
| POST | /create | Erstelle neue Offer mit eingegebenen Daten |  | application/json |
| GET | /offers | Zeige Liste aller Offers | application/json |  |
| GET | /offers/{offerID} | Zeige eine bestimmte Offer an | application/json |  |
| PUT | /offers/{offerID} | Owner: Bearbeite eine Offer wenn man der Owner dieser Offer ist & Bestätige Anfrage. Andere User: Request an Offer stellen |  | application/json |
| DELETE | /offers/{offerID} | Lösche eine Offer wenn man der Owner dieser Offer ist |  | application/json |