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

Datenstruktur:

![](https://github.com/Ro-oR/Projekt-Waesche-Weinandy-Ortlepp/blob/master/I'm%20Taking%20You/Content/User.jpeg)

2. Ticket _(Übergabe oder Mitfahrticket)_
- Ticket-ID
- Besitzer
- Art des Tickets (Besonderheiten)
- Preis

Datenstruktur:

![](https://github.com/Ro-oR/Projekt-Waesche-Weinandy-Ortlepp/blob/master/I'm%20Taking%20You/Content/Ticket.jpeg)

3. Fahrplan _(API zur Deutschen Bahn)_
- Fahrplan-ID
- Starthaltestelle
- Endhaltestelle
- Datum
- Uhrzeit
- Bahnhofdaten (weitere API)

_Noch nicht ausgearbeitet_

4. Kontakt _(Schnittstelle zwischen zwei Nutzern - ergibt sich aus Art des Tickets)_
- Kontakt-ID
- Nutzer1 (Ticketinhaber)
- Nutzer2 (Mitfahrer)
- Übergabe oder Mitnahme


### Ressourcentabelle 

Primärressourcen: offensichtlich zu modellierende Entitäten einer Domäne (Ressourcen auf oberer Ebene)
- Art der Implementierung nicht erkennbar (technische Freiheit) -> Ressourcen aus Sicht der Anwendung definieren

Subressourcen: Teile anderer Ressourcen (Ressourcen auf tieferer Ebene)
- Entscheidung ob ein Element einer Entität als eigene (Sub-)Ressource modelliert oder in die Repräsentation der Ressource integriert wird

Listenressourcen: Listen von Primärressource als weitere Ressourcen modellieren 
- Reaktion auf GET, neue Elemente über POST 

|         |Primaryressoucen       | Subressourcen                     |Listenressourcen|
| ------- | -------------         |-------------                      |-------------   |
|Nutzer   |user/user{id}          | ticket/ticket{id}                 | /user/         |
|Ticket   |ticket/ticket{id}      | user/user{id}                     | /ticket/       |

### Pfad- & Queryparameter zur API
**Fahrplan:** <br>
Pfad: timetables/v1/plan/ <br>
Query: timetables/v1/plan/{bahnhofsID}/{datum}/{stunde} 

**Bahnhof:** <br>
Pfad: stada/v2/stations <br>
Query: stada/v2/stations?searchstring={suchstring}

## REST-Tabellen

| URI                                       | METHODE       |SEMANTIK                                               | HTTP STATUSCODES  |
| -------------                             | ------------- |-------------                                          |-------------      |
|/angebote/{id}                             | GET           | Abfrage ob Parnter zu den Angeboten gefunden wurden   | 200, 404, 500     |
|/suchen/{id}                               | GET           | Abfrage ob Parnter zu den Suchen gefunden wurden      | 200, 404, 500     |
|/createUser/{name}/{kontakt}               | POST          | Fügt neuen Nutzer hinzu                               | 200, 201, 500     |
|/angebot/{id}/{start}/{ziel}/{datum}/{std} | POST          | Erstellt ein neues Angebot                            | 200, 400, 401, 404, 410, 500          |
|/suche/{id}/{start}/{ziel}/{datum}/{std}   | POST          | Erstellt eine neue Suche                              | 200, 400, 401, 404, 410,, 500     |


## Externe API
### Fahrplan:

| URI            | METHODE       |SEMANTIK                          | HTTP STATUSCODES        |
| -------------  | ------------- |-------------                      |-------------            |
|/timetables/v1/plan/{bahnhofsID}/{datum}/{stunde}     | GET           | Informationen zu den Fahrplänen eines Bahnhofs | 200, 400, 404, 410   |

### Bahnhöfe
| URI            | METHODE       |SEMANTIK                          | HTTP STATUSCODES        |
| -------------  | ------------- |-------------                      |-------------            |
|/stada/v2/stations?searchstring={suche} | GET | Abfrage der ID des Bahnhofs | 200, 400, 404, 500 |

Beim Fahrplan ist nur das Lesen der Daten verfügbar. Es können keine Daten geändert/erstellt/ gelöscht werden. Bei der Anfrage an die externe Schnittstelle werden, **Query-Parameter** genutzt, um die angefragten Daten zu erhalten. Die Rückgabe erfolgt in JSON Format.

## HTTP Statuscodes
Die Antwort eines Webservices, der nach den REST Prinzipien gestaltet ist, beinhaltet immer mindestens einen HTTP Statuscode. Die beschriebenen Codes sind aktuell noch nicht implementiert, aber so soll es wahrscheinlich am Ende sein. Im Moment ergibt alles != 200 einen Fehler. Dennoch werden alle vorläufig in der Tabelle erwähnten Codes beschrieben: 


|Code |Bezeichnung           | Erklärung                                           |
| --- | -----------          |-------------                                        |
|200  | OK                   | Erfolgreiche Anfrage.                               | 
|201  |Created| Eine neue Ressource wurde erschaffen.               |
|400  |Bad Request   | Syntax Fehler |
|401 |Unauthorized | Ungültiges Token |
|404  |Not Found           | Angeforderten Daten auf dem Server nicht gefunden.  |
|410 |Gone | Resource nicht mehr verfügbar oder gelöscht
|500  |Internal Server Error | Unerwarteter Serverfehler.                          |    


## Synchronität vs. Asynchronität
Die Ausführung unserer Anwendung läuft synchron an. Zum einem in der Handhabung der APIs, da diese schnell genug antworten und die beiden aufeinander aufbauen. Zum anderen auch im eigentlichen Ablauf, da die Asynchronität uns hier vor neue Probleme stellen würde, die nicht notwendig sind. 
Die spätere Systembenachrichtigung ist noch offen und müsste eigentlich asynchron programmiert wird. Ein erster Lösungsansatz wäre hier  Cloud 2 Device / Push Notification zu implementieren. 
