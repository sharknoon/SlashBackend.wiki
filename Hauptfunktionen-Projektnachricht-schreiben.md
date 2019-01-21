# Projektnachricht schreiben
Hier kann man eine Nachricht in einem Projekt schreiben. Dazu wird die Projekt-ID benötigt, welche durch den Hauptbildschirm abrufen, Benutzer suchen oder Projekt anlegen erlangt werden kann.

## Parameter
Folgende Parameter müssen bearbeitet werden:

|**Name**|**Typ**|**Beispielwert**|**`TEXT`**|**`EMOTION`**|**`IMAGE`**|
|-|-|-|-|-|-|
|sessionid|String (UUID)|e38e7caf-efe8-42d3-85aa-0b11fe5d1450|✔️|✔️|✔️|
|projectID|String(ObjectID)|5be0aa3084b063292ffb6756|✔️|✔️|✔️|
|messageType|String (`TEXT`/`EMOTION`/`IMAGE`)|Text|✔️|✔️|✔️|
|messageContent|String (zwischen 0 und 5000 Zeichen)|Hallo Welt|✔️|✔️|❌|
|messageSubject|String (zwischen 0 und 100 Zeichen)|Wichtige Nachricht|❌|✔️|❌|
|messageEmotion|String (Einer der unten aufgehühren Werte)|SUCCESS|❌|✔️|❌|

Ein Json könnte folgendermaßen aussehen:

`{
	"sessionid": <sessionid>,
	"status": "ADD_PROJECT_MESSAGE",
	"projectID": <chatID>,
	"messageType": "EMOTION",
	"messageContent": "Bitte alle schnell updaten, eine neue Version ist draussen!",
	"messageSubject": "Neue Version!!1!",
	"messageEmotion": "HURRY"
}`  
  
## Antwort
Der Server antzwortet nun z.B. mit folgender Antwort:  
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
Die Rückgabe ist die selbe wie bei `GET_PROJECT`, ein Projekt Objekt mit der neuen Nachricht darin.  
Zusätzlich bei einem Bildupload wird folgende Nachricht zurückgegeben:  
`{
	"status": "OK_IMAGE",
	"imageID":"5c348d8eaf4c1b2274a99309"
}`  
Diese Nachricht wird benötigt, um Die Bilddatei hochzuladen. Im Feld [Dateien](Dateien) finden Sie weitere Infos zum Bildupload.
* 	`{
		"status": "PROJECT_MESSAGE_CONTENT_TOO_LONG",
		"description": "The project message content was over 5000 characters long"
}`  
Die Nachricht war länger als 5000 Zeichen.
* 	`{
		"status": "WRONG_PROJECT_ID",
		"description": "The syntax of the project-ID was not correct"
}`  
Die ID des Projektes dem die Nachricht hinzugefügt werden soll, war keine korrekte ID (MongoDB ObjectID).
* 	`{
		"status": "NO_PROJECT_FOUND",
		"description": "No corresponding project to the project-ID was found"
}`  
Es wurde kein Projekt zu der ID gefunden.
* 	`{
		"status": "PROJECT_MESSAGE_SUBJECT_TOO_LONG",
		"description": "The project message subject was too long"
}`  
Der Betreff der Nachricht war länger als 100 Zeichen.
* 	`{
		"status": "PROJECT_MESSAGE_TYPE_INVALID",
		"description": "The project message type doesn't match the specification"
}`  
Der Typ der Nachricht entspricht nicht einem der vorgegebenen Werte.
* 	`{
		"status": "PROJECT_MESSAGE_EMOTION_NOT_SET",
		"description": "The project message emotion was not set"
}`  
Die Emotion der Nachricht wurde nicht gesetzt.