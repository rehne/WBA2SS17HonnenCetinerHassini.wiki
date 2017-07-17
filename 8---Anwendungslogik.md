# Dienstgeber

## User-Methoden

### GET users

In dem GET-user-Request lesen wir mit readFile die Datenbank ein, speichern diese in einer Variabel, welche danach ausgeben wird.  

Pseudo-Code:

readFile(database.json...){
    var user = data;
    res.status(200).send(user.users);
  }


### POST users
In dem POST-user-Request lesen wir mit readFile die Datenbank ein und speichern diese in einer Variabel. In einer for-Schleife suchen wir die ID des letzten angelegten User und speichern diese in die var max_index, um dem als nächstes anzulegenden User, die nächste freie ID vergeben zu können. 
  

    for (var i = 0; i < user.users.length; i++){
      if (user.users[i].id > max_index){
       var max_index = ID des letzten Users;
      }
    }

Daraufhin checken wir ob der angegebene Username bereits bei einem anderen User vergeben ist. Ist dies der Fall, geben wir eine Fehlermeldung raus. Mit einer weiteren if-Abfrage überprüfen wir, ob alle notwendigen Eigenschaften des zu anlegenden Users vollständig ausgefüllt wurden. Mit push() werden die einzelnen Eigenschaften in die Datenbank "gepusht". Mit writeFile() überschreiben wir die Datenbank.

      user.users.push({
        "id" füllen,
        "firstname" füllen,
        "lastname" füllen,
        ...
      });
      fs.writeFile(database.json);



### GET users/:userID

### PUT users/:userID

### DEL users/:userID


Offer-Methoden

### GET offers

### POST offers

### GET offers/:offerID

### PUT offers/:offerID

### DEL offers/:offerID





#Dienstnutzer