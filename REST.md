# Representational State Transfer (REST)

* Was ist das? Programmierparadigma für verteilte Systeme (Web Services)

* Wozu brauch man dies? Architekturstil abbilden, der die Anforderungen des World Wide Web darstellt

* Wie funktioniert das Ganze? Die fünf REST Prinzipien (Constrains) bilden die Grundlage: 

**1. Adressierbarkeit:** Ermittlung der Ressourcen und jede erhält einen Unique Ressource Identifier (URI) zur eindeutigen Identifizierung
**2. Repräsentation:** Jede Ressource wird durch eine oder mehrere Repräsentationen beschreiben (JSON, XML...). Eine * Repräsentation kommuniziert den Zustand zwischen Client und Server. 
**3. Zustandslosigkeit:** Jeder Schritt eines Dialoges wird nicht auf dem Server gespeichert (Informationen werden erneut gesendet)und ist somit unabhängig von den anderen sein
**4. Allgemeingültige Operationen:** Für alle Ressourcen wird ein gleichermaßen gültiger Satz von Operationen definiert: CREATE (erschaffen), READ (lesen), UPDATE (ändern) und DELETE (löschen) -> CRUD-Operationen. 
**5. Hypermedia:** Verlinkung von einer Ressourcen auf andere Ressourcen



## Identifikation der Ressourcen
1. Nutzer __(ein Nutzer ist in einem Moment entweder Mitfahrer oder Ticketinhaber)__
2. Ticket _(Übergabe oder Mitfahrticket)_
3. Kontakt _(Schnittstelle zwischen zwei Nutzern - ergibt sich aus Art des Tickets)_
4. Fahrplan _(API zur Deutschen Bahn)_



## REST-Tabellen
NUTZER: 
| URI           | METHODE       |SEMANKTIK                         |HTTP STATUSCODES         |
| ------------- | ------------- |-------------                     |-------------            |
|/User          | GET           | Informationen von allen Nutzern  |200, 400, 404, 500       |
|/User/{id}     | GET           | Informationen eines best. Nutzers| 200, 400, 404, 500      |
|/User          | POST          | Fügt neuen Nutzer hinzu          | 200, 201, 400,500       |
|/User/{id}     | PUT           | Aktualisiert die Nutzerdaten     | 200, 204, 404, 409, 500 |
|/User/{id}     | DELETE        | Entfernt einen Nutzer            | 200,404, 405, 500       |

Ticket: 
| URI           | METHODE       |SEMANKTIK                         |HTTP STATUSCODES         |
| ------------- | ------------- |-------------                     |-------------            |
|/Ticket        | GET           | Informationen von allen Nutzern  |200, 400, 404, 500       |
|/Ticket/{id}   | GET           | Informationen eines best. Nutzers| 200, 400, 404, 500      |
|/Ticket        | POST          | Fügt neuen Nutzer hinzu          | 200, 201, 400,500       |
|/Ticket/{id}   | PUT           | Aktualisiert die Nutzerdaten     | 200, 204, 404, 409, 500 |
|/Ticket/{id}   | DELETE        | Entfernt einen Nutzer            | 200,404, 405, 500       |

Kontakt:

***
