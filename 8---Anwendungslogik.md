# Dienstgeber

## User-Methoden

### POST users
In unserem Verleih-Service registrieren sich User, um eigene Offer anlegen und Offers anderer Users ausleihen zu können. Die Registrierung vollziehen wir durch die POST-user-Ressource. Ein User wird angelegt und in unserer Datenbank gespeichert.

### GET users/:userID
Die GET-user/:userID-Ressource ermöglicht einem Nutzer des Services einen User angezeigt zu bekommen und sich seine Offers anschauen zu können. Dies ermöglichen wir, indem wir die Datenbank mit einer for-Schleife durchlaufen und beim Finden eines Users mit der angegebenen userID, wird dieser User mit seinen Offers ausgegeben.

## Offer-Methoden

### POST offers
Um ein Offer zum Verleih anbieten zu können, muss ein User diese erstellen. Dafür dient die POST-offers-Ressource. Er speichert neu angelegte Offers in die Datenbank. Der User der den Offer anlegt, kriegt diesen auch in seiner eigenen Offer-Liste eingespeichert, sodass bei der Ausgabe dieses Users, seine Offer mitausgegeben werden.

### PUT offers/:offerID
Die PUT-offers/:offerID-Ressource dienst hauptsachlich um ein Offer zu verleihen. Denn wenn ein User ein Offer ausleiht, wird dessen Verfügbarkeit auf false gesetzt und im Offer vermerkt, wer es ausgeliehen hat und an welchem Standort es sich nun befindet.




# Dienstnutzer

Der Dienstnutzer kommuniziert direkt mit dem Anwendungsnutzer, Dienstgeber und der GoogleMaps API. Er übermittelt die Daten vom Dienstgeber zum Anwendungsnutzer und umgekehrt. Bei dem GoogleMaps Service holt sich der Dienstnutzer die Standorte der einzelner User und Offers. Dies verschafft dem Anwendungsnutzer jederzeit einen Überblick über seine verliehenen Offers und weiß sofort, wo sie sich befinden.
Mit dem GET/status/:offerID-Request bekommt der Dienstnutzer die Information über die Verfügbarkeit eines Offers vom Dienstgeber und übermittelt sie an den Anwendungsnutzer. So sieht der Anwendungsnutzer ob ein Offer verliehen oder frei zum ausleihen ist.
Der //GET/loaner/:offerID-Request erhält der Dienstnutzer von Dienstgeber die Information von wem der gewünschte Offer ausgeliehen ist. Auch hier ermöglicht dies dem Anwendungsnutzer zu erfahren, bei welchem User sich sein Offer zur Zeit befindet.

