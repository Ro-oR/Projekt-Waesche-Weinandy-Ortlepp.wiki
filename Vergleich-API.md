### Einbindung eines externe Webservices 
_Ein externer Webservice ist definiert als zusätzliche Web-Anwendung, die innerhalb einer Hauptanwendung genutzt wird. Verglichen werden die APIs verschiedener Verkehrsbetriebe._

| Fahrplan API | Deutsche Bahn | KVB | VRS |
| ---: | :---: | :---: | :---: |
| Kosten | kostenlos | kostenlos | kostenlos |
| Requests | unlimitiert | Nicht öfter als<br/>alle 10 Minuten | Maximale Anfragen<br/>pro Tag|
| Region | Deutschlandweit | Köln | eingeschränkter<br/>Rhein-Sieg-Kreis |
| Aktualität | 	05/Jul/2019 | 12/Dec/2019 | Keine Angabe |
| Kompatibilität | JSON/XML | JSON/CSV | GTFS/TRIAS/ASS |
| Einschränkungen des<br/>Datenschutzes | geltendes<br/>deutsches<br/>Datenschutzrecht | geltendes<br/>deutsches<br/>Datenschutzrecht | geltendes<br/>deutsches<br/>Datenschutzrecht |

Wir haben uns für die API der DB entschieden, da sie als einzige unlimitierte Anfragen erlaubt und das JSON Format unterstützt. JSON als Datenformat ist sinnvoll, da es verglichen mit anderen Formaten einfacher zu verstehen ist und JavaScript bereits Methoden zur Verfügung stellt. 