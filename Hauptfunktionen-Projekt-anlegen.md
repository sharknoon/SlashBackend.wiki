
# Projekt anlegen
Hier kann man ein neues Projekt anlegen.

## Parameter
Folgende Parameter müssen bearbeitet werden:

|**Name**|**Typ**|**Beispielwert**|
|-|-|-|
|sessionid|String (UUID)|e38e7caf-efe8-42d3-85aa-0b11fe5d1450|
|projectName|String|HelloWorldProject|
|projectDescription|String|Test123, dies ist ein mega Projekt :)|
|projectMembers|Array von Strings (IDs)|a6345d0278adc55d3474f5|
|projectOwner|String (Optional)|a6345d0278adc55d3474f5|
|withProjectImage|boolean|false|

Folgendes JSON muss gesendet werden

`{
	"sessionid": <sessionid>,
	"status": "ADD_PROJECT",
	"projectName": <projectName>,
	"projectDescription": <projectDescription>,
	"projectMembers": ["a6345d0278adc55d3474f5"],
	"projectOwner": "a6345d0278adc55d3474f5",
	"withProjectImage": false
}`

## Antwort
Der Server antzwortet nun z.B. mit folgender Antwort

* `{
	"status": "OK_PROJECT",
	"project": {
		"id": "5be0b0dd0ab4e53cc82294f3",
		"name": "HalloWeltProjekt",
		"description": "Beep Boop Test123",
		"image": "5c34d5eb887aa71e787265b8",
		"creationDate": "2018-11-05T22:06:37.052",
		"usernames": [{
				"id": "5be0a9d584b063292ffb66cf",
				"username": "pa.kempf",
				"sentiment": {
					"polarity": "NEUTRAL",
					"subjectivity": "OBJECTIVE"
				},
				"image" : ObjectId("5c3614620d357e27f8a6ad8b")
			}, {
				"id": "5be0b0a284b063292ffb7160",
				"username": "Sharknoon2",
				"sentiment": {
					"polarity": "NEUTRAL",
					"subjectivity": "OBJECTIVE"
				},
				"image" : ObjectId("5c3614620d357e27f8a6ad8b")
			}
		],
		"projectOwner": "5be0a9d584b063292ffb66cf",
		"sentiment": {
			"polarity": "NEUTRAL",
			"subjectivity": "OBJECTIVE"
		},
		"messages": []
	}
}`  
Das Projekt `HalloWeltProjekt` besitzt eine ID, einen Namen, ein Bild, ein Erstelldatum und eine Liste von BenutzerIDs. Es wurde erfolgreich erstellt.
* `{
		"status": "WRONG_PROJECT_NAME",
		"description": "The project name doesn't match the specifications"
}`  
Der Name des Projektes ist entweder leer oder länger als 20 Zeichen.  
* `{
		"status": "WRONG_PROJECT_DESCRIPTION",
		"description": "The project description doesn't match the specifications"
}`  
Die Beschreibung des Projektes ist entweder leer oder länger als 200 Zeichen.  

* `{
	"status": "WRONG_PROJECT_OWNER",
	"description": "The project owner is not a valid id"
}`  
Der Projektbesitzer (aka Scrum Master) ist keine valide ID oder existiert nicht.  