# Projektbenutzer hinzufügen/entfernen
Hier können Benutzer eines Projektes hinzugefügt oder entfernt werden.

## Parameter
Folgende Parameter müssen bearbeitet werden:

|**Name**|**Typ**|**Beispielwert**|
|-|-|-|
|sessionid|String (UUID)|e38e7caf-efe8-42d3-85aa-0b11fe5d1450|
|projectID|String (ObjectID)|5be0a9d584b063292ffb66cf|
|users|Array von Strings (ObjectIDs)|[5be0a9d584b063292ffb66cf]|
|addUsers|Boolean|true (default)|
  
Der Parameter `addUsers` gibt an ob die entsprechende Benutzer dem Projekt hinzugefügt oder entfernt werden sollen.

Folgendes JSON muss gesendet werden

`{
	"sessionid": <sessionid>,
	"status": "MODIFY_PROJECT_USERS",
	"projectID": <projectID>,
	"users": [<userIDs>],
	"addUsers": <addUsers>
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
Diese Fehlermeldung kommt zurück, wenn mindestens ein Benutzer mit seiner ID nicht gefunden wurde.
* 	`{
		"status": "NO_PROJECT_FOUND",
		"description": "No project with the specified id was found"
	}`  
Diese Fehlermeldung kommt zurück, wenn kein Projekt mit dieser ID gefunden wurde.