# Projektbesitzer hinzufügen/ändern/löschen  
Hier kann der Projektbesitzer hinzugefügt / geändert / gelöscht werden.

## Parameter
Folgende Parameter müssen bearbeitet werden:

|**Name**|**Typ**|**Beispielwert**|
|-|-|-|
|sessionid|String (UUID)|e38e7caf-efe8-42d3-85aa-0b11fe5d1450|
|projectID|String (ObjectID)|5be0a9d584b063292ffb66cf|
|projectOwner|String (ObjectID)|5be0a9d584b063292ffb66cf|
  
Soll der Projektbesitzer gelöscht werden, so kann das Feld ProjektOwner entweder weggelassen werden, null oder leer sein.

Folgendes JSON muss gesendet werden

`{
	"sessionid": <sessionid>,
	"status": "MODIFY_PROJECT_OWNER",
	"projectID": <projectID>,
	"projectOwner": <userID>
}`


## Antwort
* 	`{
	"status": "OK"
	}`  
Es hat alles einwandfrei geklappt.
* 	`{
		"status": "NO_USER_FOUND",
		"description": "No user with the specified id was found"
	}`  
Diese Fehlermeldung kommt zurück, wenn kein Benutzer mit dieser ID gefunden wurde.
* 	`{
		"status": "NO_PROJECT_FOUND",
		"description": "No project with the specified id was found"
	}`  
Diese Fehlermeldung kommt zurück, wenn kein Projekt mit dieser ID gefunden wurde.