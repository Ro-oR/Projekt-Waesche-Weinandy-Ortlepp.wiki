# Deutsche Bahn

## Beschreibung:
Über die API der Deutschen Bahn werden die IDs der einzelnen Bahnhöfe und Haltestellen sowie der Fahrplan abgerufen und bereitgestellt zur Weiterverarbeitung.
## Fail Kriterien:
* Es werden keine Fahrpläne heruntergeladen
* Es werden keine IDs heruntergeladen
## Exit Kriterien:
Sowohl die Fahrpläne als auch die IDs der Bahnhöfe werden heruntergeladen und gespeichert
## Fallback:
* Eventuell Suche nach anderen API's
* (Zu Testzwecken: Fahrplan ausdenken)
***


# Testprotokoll
| Protokoll | |
| --- | --- |
| Test des http requests der DB API | Bestanden |
| Überprüfung des von GET zurückgegebenen Dateiformat | Bestanden |
| Überprüfung der Fahrpläne der API | steht noch aus |