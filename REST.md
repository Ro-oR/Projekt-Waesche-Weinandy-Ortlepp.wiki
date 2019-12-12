# Representational State Transfer (REST)

* Was ist das? Programmierparadigma für verteilte Systeme (Web Services) -> Abstraktion der Struktur und des Verhaltens des WWW

* Wozu brauch man dies? Architekturstil abbilden, der die Anforderungen des World Wide Web darstellt

* Wie funktioniert das Ganze? Die fünf REST Prinzipien (Constrains) bilden die Grundlage: 
  
  * **1. Adressierbarkeit:** Ermittlung der Ressourcen und jede erhält einen Unique Ressource Identifier (URI) zur eindeutigen Identifizierung
  * **2. Repräsentation:** Jede Ressource wird durch eine oder mehrere Repräsentationen beschreiben (JSON, XML...). Eine * Repräsentation kommuniziert den Zustand zwischen Client und Server. 
  * **3. Zustandslosigkeit:** Jeder Schritt eines Dialoges wird nicht auf dem Server gespeichert (Informationen werden erneut gesendet)und ist somit unabhängig von den anderen sein
  * **4. Allgemeingültige Operationen:** Für alle Ressourcen wird ein gleichermaßen gültiger Satz von Operationen definiert: CREATE (erschaffen), READ (lesen), UPDATE (ändern) und DELETE (löschen) -> CRUD-Operationen. 
  * **5. Hypermedia:** Verlinkung von einer Ressourcen auf andere Ressourcen

_Die Bezeichnung „Representational State Transfer“ soll den Übergang vom aktuellen Zustand zum nächsten Zustand (state) einer Applikation verbildlichen. Dieser Zustandsübergang erfolgt durch den Transfer der Daten, die den nächsten Zustand repräsentieren_



## Identifikation der Ressourcen
1. Nutzer _(ein Nutzer ist in einem Moment entweder Mitfahrer oder Ticketinhaber)_
- Nutzer-ID
- Name
- Kontaktinformation
- Ticketinhaber 
  - Angebot
- Mitfahrer
  - Suche

2. Ticket _(Übergabe oder Mitfahrticket)_
- Ticket-ID
- Besitzer
- Art des Tickets (Besonderheiten)
- Preis

3. Kontakt _(Schnittstelle zwischen zwei Nutzern - ergibt sich aus Art des Tickets)_
- Kontakt-ID
- Nutzer1 (Ticketinhaber)
- Nutzer2 (Mitfahrer)
- Übergabe oder Mitnahme

4. Fahrplan _(API zur Deutschen Bahn)_
- Fahrplan-ID
- Starthaltestelle
- Endhaltestelle
- Datum
- Uhrzeit
- Bahnhofdaten 


## REST-Tabellen
### Nutzer: 

| URI           | METHODE       |SEMANKTIK                         | HTTP STATUSCODES        |
| ------------- | ------------- |-------------                     |-------------            |
|/User          | GET           | Informationen von allen Nutzern  |200, 400, 404, 500       |
|/User/{id}     | GET           | Informationen eines best. Nutzers| 200, 400, 404, 500      |
|/User          | POST          | Fügt neuen Nutzer hinzu          | 200, 201, 400,500       |
|/User/{id}     | PUT           | Aktualisiert die Nutzerdaten     | 200, 204, 404, 409, 500 |
|/User/{id}     | DELETE        | Entfernt einen Nutzer            | 200,404, 405, 500       |

### Ticket: 

| URI           | METHODE       |SEMANKTIK                         | HTTP STATUSCODES        |
| ------------- | ------------- |-------------                     |-------------            |
|/Ticket        | GET           | Informationen von allen Tickets  |200, 400, 404, 500       |
|/Ticket/{id}   | GET           | Informationen eines best. Tickets| 200, 400, 404, 500      |
|/Ticket        | POST          | Fügt neues Ticket hinzu          | 200, 201, 400,500       |
|/Ticket/{id}   | PUT           | Aktualisiert die Ticketdaten     | 200, 204, 404, 409, 500 |
|/Ticket/{id}   | DELETE        | Entfernt ein Ticket              | 200,404, 405, 500       |

### Kontakt:

| URI           | METHODE       |SEMANKTIK                          | HTTP STATUSCODES        |
| ------------- | ------------- |-------------                      |-------------            |
|/Ticket        | GET           | Informationen von allen Kontakten |200, 400, 404, 500       |
|/Ticket/{id}   | GET           | Informationen eines best. Kontakts| 200, 400, 404, 500      |
|/Ticket        | POST          | Fügt neuen Kontakt hinzu          | 200, 201, 400,500       |
|/Ticket/{id}   | PUT           | Aktualisiert die Kontaktdaten     | 200, 204, 404, 409, 500 |
|/Ticket/{id}   | DELETE        | Entfernt einen Kontakt            | 200,404, 405, 500       |

### Fahrplan:

| URI            | METHODE       |SEMANKTIK                          | HTTP STATUSCODES        |
| -------------  | ------------- |-------------                      |-------------            |
|/Ttimetable     | GET           | Informationen zu allen Fahrplänen |200, 400, 404, 500       |
|/Timetable/{id} | GET           | Informationen einem best. Fahrplan| 200, 400, 404, 500      |
|/Timtable       | POST          | Fügt neuen Fahrplan hinzu         | 200, 201, 400,500       |
|/Timetable/{id} | PUT           | Aktualisiert die Fahrplandaten    | 200, 204, 404, 409, 500 |
|/Timetable/{id} | DELETE        | Entfernt einen Fahrplan           | 200,404, 405, 500       |

## HTTP Statuscodes
Die Antwort eines Webservices, der nach den REST Prinzipien gestaltet ist, beinhaltet immer mindestens einen HTTP Statuscode. Die benutzten Codes erklären sich folgendermaßen: 
### Erfolg: 2xx

|Code |Bezeichnung  | Erklärung                     |
| --- | ----------- |-------------                      |
|200  | OK          | Erfolgreiche Anfrage. Die Antwort erhö            | 
|201  |CREATED      | Informationen einem best. Fahrplan| 
|204  |NO CONTENT   | user/user{id}                     |    




Primärressourcen: offensichtlich zu modellierende Entitäten einer Domäne (Ressourcen auf oberer Ebene)
- Art der Implementierung nicht erkennbar (technische Freiheit) -> Ressourcen aus Sicht der Anwendung definieren

Subressourcen: Teile anderer Ressourcen (Ressourcen auf tieferer Ebene)
- Entscheidung ob ein Element einer Entität als eigene (Sub-)Ressource modelliert oder in die Repräsentation der Ressource integriert wird

Listenressourcen: Listen von Primärressource als weitere Ressourcen modellieren 
- Reaktion auf GET, neue Elemente über POST 

Resourcentabelle 

|         |Primaryressoucen       | Subressourcen                     |Listenressourcen|Pfadparameter| Queryparameter |
| ------- | -------------         |-------------                      |-------------   |-------------|-------------   |
|Nutzer   |user/user{id}          | ticket/ticket{id}                 | /user/         |user{id}     |                |
|Ticket   |ticket/ticket{id}      | Informationen einem best. Fahrplan| /ticket/       |ticket{id}   |                |
|Kontakt  |contact/contact{id}    | user/user{id}                     | /contact/      |contact{id}  |                |   
|Fahrplan |timetable/timetable{id}| Aktualisiert die Fahrplandajten   | /cars/         |timetable{id}|                |
