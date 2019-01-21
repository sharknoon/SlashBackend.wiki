# Benutzer abrufen
Hier können Benutzer anhand dessen ID abgerufen werden.

## Parameter
Folgende Parameter müssen bearbeitet werden:

|**Name**|**Typ**|**Beispielwert**|
|-|-|-|
|sessionid|String (UUID)|e38e7caf-efe8-42d3-85aa-0b11fe5d1450|
|userID|String (ObjectID)|5be0a9d584b063292ffb66cf|

Folgendes JSON muss gesendet werden

`{
	"sessionid": <sessionid>,
	"status": "GET_USER",
	"userID": <userID>
}`


## Antwort
Der Server antzwortet nun z.B. mit folgender Antwort

* 	`{
    	"status": "OK_USER",
    	"user": {
        		"id": "5be0aa3084b063292ffb6756",
        		"username": "sharknoon",
        		"sentiment": {
        			"polarity": "NEUTRAL",
        			"subjectivity": "OBJECTIVE"
        		},
        		"image" : ObjectId("5c3614620d357e27f8a6ad8b")
    		}
	}`  
Zurück kommen die IDs, die Benutzernamen und die Stimmung der gefundenen Benutzer. Bei keinem Treffer ist das Array leer.
* 	`{
		"status": "NO_USER_FOUND",
		"description": "No user with the specified id was found"
	}`  
Diese Fehlermeldung kommt zurück, wenn kein Benutzer mit dieser ID gefunden wurde.