# Dienstgeber

## User-Methoden

### POST users
In unserem Verleih-Service registrieren sich User, um eigene Offer anlegen und Offers anderer Users ausleihen zu können. Die Registrierung vollziehen wir durch dien POST-user-Request. Ein User wird angelegt und in unserer Datenbank gespeichert.

### GET users/:userID
Der GET-user/:userID-Request ermöglicht einem Nutzer des Services einen User angezeigt zu bekommen und sich seine Offers anschauen zu können. Dies ermöglichen wir, indem wir die Datenbank mit einer for-Schleife durchlaufen und beim Finden eines Users mit der angegebenen userID, wird dieser User mit seinen Offers ausgegeben.

Offer-Methoden

### POST offers
Um ein Offer zum Verleih anbieten zu können, muss ein User diese erstellen. Dafür dient der POST-offers-Request. Er speichert neu angelegte Offers in die Datenbank. Der User der den Offer anlegt, kriegt diesen auch in seiner eigenen Offer-Liste eingespeichert, sodass bei der Ausgabe dieses Users, seine Offer mitausgegeben werden.

### GET offers/:offerID

### PUT offers/:offerID
Der PUT-offers/:offerID-Request dienst hauptsachlich um ein Offer zu verleihen. Denn wenn ein User ein Offer ausleiht, wird dessen Verfügbarkeit auf false gesetzt und im Offer vermerkt, wer es ausgeliehen hat und an welchem Standort es sich nun befindet.




#Dienstnutzer