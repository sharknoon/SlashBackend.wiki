# Hauptbildschirm-Informationen
Im Hauptbildschirm sind alle Projekte des Nutzers und die letzten 6 Chats zu sehen.

## Parameter
Folgende Parameter müssen bearbeitet werden:

|**Name**|**Typ**|**Beispielwert**|
|-|-|-|
|sessionid|String (UUID)|e38e7caf-efe8-42d3-85aa-0b11fe5d1450|

Folgendes JSON muss gesendet werden

`{
	"sessionid": <sessionid>",
	"status": "GET_HOME"
}`


## Antwort
Der Server antwortet nun z.B. mit folgender Antwort

`{
	"status": "OK_HOME",
	"projects": [{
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
					"type": "EMOTION",
					"subject": "Neue Version!!1!",
					"content": "Bitte alle schnell updaten, eine neue Version ist draussen!",
					"creationDate": "2018-11-26T14:28:36",
					"sender": "5be0b0a284b063292ffb7160",
					"emotion": "HURRY"
				}, {
					"type": "IMAGE",
					"content": "",
					"creationDate": "2019-01-09T17:03:09",
					"sender": "5c361b3d0d357e27f8a6b40d",
					"image": "5c361b3d0d357e27f8a6b40e"
				}
			]
		}
	],
	"chats": [{
			"id": "5c37282a0d357e27f8a6ba16",
			"personA": "5be0b0a284b063292ffb7160",
			"personB": "5be0a9d584b063292ffb66cf",
			"partnerUsername": "pa.kempf",
			"creationDate": "2019-01-10T12:10:34",
			"messages": [{
					"type": "TEXT",
					"content": "Hallo zusammen",
					"creationDate": "2019-01-10T12:11:50",
					"sender": "5be0b0a284b063292ffb7160"
				}
			]
		}
	]
}`  
In diesem Beispiel sieht man ein Projekt und ein Chat.  
Das Projekt `HalloWeltProjekt` besitzt eine ID, einen Namen, eine Beschreibung, ein Bild, ein Erstelldatum, eine Liste von BenutzerIDs, eine Liste mit Nachrichten, eine Stimmung und einen ProjektOwner.  
Jede Nachricht besitzt eine SenderID, ein Erstelldatum, einen Typ und ein Inhalt. Manche Nachrichten beinhalten (je nach Typ) noch ein Betreff, eine Emotion oder ein Bild als ID.  
Der Chat zwischen dem Sender und `pa.kempf` besitzt ein Erstelldatum, die IDs beider Teilnehmer, eine Chat-ID, ein Erstelldatum und eine Liste von Nachrichten.
