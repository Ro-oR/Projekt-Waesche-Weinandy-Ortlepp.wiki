| RESOURCE      | METHODE       |SEMANKTIK                         |  CONTENTTYPE     |HTTP STATUSCODES         |
| ------------- | ------------- |-------------                     |-------------     |-------------            |
|/User          | GET           | Informationen von allen Nutzern  | Applikation/JSON |200, 400, 404, 500       |
|/User/{id}     | GET           | Informationen eines best. Nutzers| Applikation/JSON | 200, 400, 404, 500      |
|/User          | POST          | Fügt neuen Nutzer hinzu          | Applikation/JSON | 200, 201, 400,500       |
|/User/{id}     | PUT           | Aktualisiert die Nutzerdaten     | Applikation/JSON | 200, 204, 404, 409, 500 |
|/User/{id}     | DELETE        | Entfernt einen Nutzer            | Applikation/JSON | 200,404, 405, 500       |

***
