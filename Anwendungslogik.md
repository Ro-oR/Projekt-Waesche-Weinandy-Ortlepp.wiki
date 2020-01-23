### Domänenmodell als Grundlage für die weitere Ausarbeitung:
<img src="https://github.com/Ro-oR/Projekt-Waesche-Weinandy-Ortlepp/blob/master/I'm%20Taking%20You/Content/Domänenmodell.jpeg">

***
### Anwendungsfall
_Ein Anwendungsfall beschreibt alle möglichen Szenarien, die eintreten können, wenn ein Akteur versucht, mit Hilfe des betrachteten Systems ein bestimmtes fachliches Ziel zu erreichen. Er beschreibt, was inhaltlich beim Versuch der Zielerreichung passieren kann und abstrahiert von konkreten technischen Lösungen._

<img src="https://github.com/Ro-oR/Projekt-Waesche-Weinandy-Ortlepp/blob/master/I'm%20Taking%20You/Content/Anwendungsfall.jpeg">

Erklärung:
- Nutzer ist zu einem Zeitpunkt entweder Ticketinhaber oder Mitfahrer, niemals beides gleichzeitig. Bei der nächsten Anfrage kann der Ticketinhaber aber auch zum Mitfahrer werden oder andersrum. 
- Mitfahrer suchen Tickets -> über Fahrstrecke oder über Fahrschein 
- Ticketinhaber bieten Tickets an -> Plätze (über Fahrstrecke) oder das gesamte Ticket (Fahrschein) _(Studententicket und Gruppenticket funktionieren prinzipiell gleich)_


Beispiel: Suche über Fahrstrecke

Nutzer A bietet Sonntagsabends um 18:00 eine Fahrt von Bonn HBF nach Köln HBF an. Nutzer B sucht die gleiche Fahrstrecke zu einer ähnlichen Zeit. Beide Nutzer erhalten eine Nachricht, dass ein Reisepartner gefunden wurde und können miteinander in Kontakt treten. 

### Ausarbeitung der Domänenentität Kontakt

Der Kontakt besteht zunächst einmal aus dem Ticketsucher und dem Ticketinhaber. Diese beiden kommen über die Anfrage nach einem Ticket zusammen. Dies kann entweder das Angebot eines Übergabetickets der aber ein Mitfahrticket sein. Beim Übergabeticket wird nach einem bestimmten Zeitraum und einer lokalen Einschränkung gesucht. Das Mitfahrticket wird für eine exakte Strecke und Uhrzeit bereitgestellt. Stimmen jetzt die Anfrage und das Angebot nach einer Ticketform überein, passiert folgendes: 

**1. Beide Benutzer stellen eine Anfrage zur Aktualisierung an das System.**

**2. Die Antwort ist, dass ein Reisepartner gefunden wurden.**

**3. Das System stellt die jeweiligen Kotaktdaten des anderen Person zur Verfügung.** _Hier kann jeder selbst entscheiden, was er angeben möchte, eine Kontaktmöglichkeit ist jedoch Pflicht. Beispiele sind die Telefonnummer oder eine Email-Adresse._

**4. Mitfahrer und Ticketinhaber kontaktieren sich außerhalb des Systems und vereinbaren alles weitere.** _Eine Weiterentwicklung für ITY wäre ein implementierter Messaging-Service, wie bei den Schnittstellen angedeutet. Da wir aber schon ordentlich Arbeit und Schwierigkeiten mit der aktuellen Umsetzung hatten, haben wir dies weggelassen._


***

# Schnittstellen 

1. Kontakt: Interne Server-Schnittstelle _(Umsetzung in Arbeit)_

2. Deutsche Bahnschnittstelle: Realisiert die Suche nach gemeinsamen Fahrstrecken. 
    - [Alternative APIs](https://github.com/Ro-oR/Projekt-Waesche-Weinandy-Ortlepp/wiki/Vergleich-API) & [Proof of Concept (PoC)](https://github.com/Ro-oR/Projekt-Waesche-Weinandy-Ortlepp/wiki/Proof-of-Concepts)

### Weitere Schnittstelle, die aber für die Abgabe nicht realisiert werden

3. Message-Schnittstelle (z.B. zu WhatsApp/Telegramm): vereinfacht das miteinander in Kontakt treten _(noch nicht ausgereift)

4. Systembenachrichtigungschnittstelle: Lösung mittels Cloud 2 Device / Push Notification Service 



