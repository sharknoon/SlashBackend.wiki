# Benutzer suchen
Hier können Benutzer (bzw. dessen IDs) anhand von Benutzernamen gesucht werden.

## Parameter
Folgende Parameter müssen bearbeitet werden:

|**Name**|**Typ**|**Beispielwert**|
|-|-|-|
|sessionid|String (UUID)|e38e7caf-efe8-42d3-85aa-0b11fe5d1450|
|search|String|arknoo|

Folgendes JSON muss gesendet werden

`{
	"sessionid": <sessionid>,
	"status": "GET_USERS",
	"search": <search>
}`


## Antwort
Der Server antzwortet nun z.B. mit folgender Antwort

* 	`{
		"status": "OK_USERS",
		"users": [{
				"id": "5be0b0a284b063292ffb7160",
				"username": "Sharknoon2",
				"sentiment": {
					"polarity": "NEUTRAL",
					"subjectivity": "OBJECTIVE"
				},
				"image" : ObjectId("5c3614620d357e27f8a6ad8b")
			}
		]
	}`  
Zurück kommen die IDs, die Benutzernamen, die Stimmungen und das Profilbild der gefundenen Benutzer. Bei keinem Treffer ist das Array leer.