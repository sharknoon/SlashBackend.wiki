# Projekt abrufen
Hier kann man bestehende Projekte abrufen.

## Parameter
Folgende Parameter müssen bearbeitet werden:

|**Name**|**Typ**|**Beispielwert**|
|-|-|-|
|sessionid|String (UUID)|e38e7caf-efe8-42d3-85aa-0b11fe5d1450|
|projectID|String(UUID)|6e7954fc-02e3-49d0-b5ec-1a5d0d7ca6be|

Folgendes JSON muss gesendet werden

`{
	"sessionid": <sessionid>,
	"status": "GET_PROJECT",
	"projectID": <projectID>
}`

## Antwort
Der Server antzwortet nun z.B. mit folgender Antwort

* 	`{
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
		"messages": [{
				"type": "IMAGE",
				"content": "",
				"creationDate": "2019-01-09T17:03:09",
				"sender": "5c361b3d0d357e27f8a6b40d",
				"image": "5c361b3d0d357e27f8a6b40e"
			}, {
				"type": "EMOTION",
				"subject": "Neue Version!!1!",
				"content": "Bitte alle schnell updaten, eine neue Version ist draussen!",
				"creationDate": "2018-11-26T14:28:36",
				"sender": "5be0b0a284b063292ffb7160",
				"emotion": "HURRY"
			}
		]
	}
}`  
Das Projekt `HalloWeltProjekt` besitzt eine ID, einen Namen, ein Bild, ein Erstelldatum und eine Liste von BenutzerIDs. Es wurde erfolgreich gefunden und zurückgegeben.
* 	`{
		"status": "WRONG_PROJECT_ID",
		"description": "The specified projectID doesn't conform to the right syntax"
	}`  
Die ID des Projektes ist keine valide UUID.
* 	`{
		"status": "NO_PROJECT_FOUND",
		"description": "No project with the specified id was found"
	}`  
Das Projekt mit der ID wurde nicht gefunden.