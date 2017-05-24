| Ressource | Methode | Semantik | Content-Type(req) | Content-Type(res) |
| ----- | ----- | ----- | ----- | ----- |
| GET | / | Wenn nicht eingeloggt > Zeige Startseite mit Möglichkeit zum Login oder Registrieren |
| GET | /register | Registrierungsform anzeigen |
| POST | /register | Sende Registrierungsformular und legen neuen Benutzer an |
| GET | /login | Logge Benutzer ein |
| POST | /login | use |
| GET | /dashboard | Zeige Dashboard mit Offers an |
| GET | /logout | Benutzer ausloggen |
| GET | /profile | Profil des eingeloggten Benutzers anzeigen |
| GET | /profile/{profileID} | Profil eines anderen Benutzers anzeigen |
| GET | /profile/edit | Form zum Bearbeiten des Profils des eingeloggten Benutzers anzeigen |
| PUT | /profile/edit | neue Daten im Profil speichern |
| DELETE | /profile/edit | Benutzerprofil löschen |
| GET | /profile/offers | Übersicht von eigenen Offers |
| GET | /create | Zeige Formular für eine neue Offer an |
| POST | /create | Erstelle neue Offer mit eingegebenen Daten |
| GET | /offers | Zeige Liste aller Offers |
| GET | /offers/{offerID} | Zeige eine bestimmte Offer an |
| PUT | /offers/{offerID} | Owner: Bearbeite eine Offer wenn man der Owner dieser Offer ist & Bestätige Anfrage. Andere User: Request an Offer stellen |
| DELETE | /offers/{offerID} | Lösche eine Offer wenn man der Owner dieser Offer ist |