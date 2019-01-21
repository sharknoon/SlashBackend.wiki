# Chatnachricht schreiben
Hier kann man eine Chat-Nachricht schreiben. Dazu wird die Chat-ID benötigt, welche im Schritt [Chat anlegen und abrufen](Hauptfunktionen/Chat anlegen und abrufen) erlangt werden kann.

## Parameter
Folgende Parameter müssen bearbeitet werden:

|**Name**|**Typ**|**Beispielwert**|**`TEXT`**|**`EMOTION`**|**`IMAGE`**|
|-|-|-|-|-|-|
|sessionid|String (UUID)|e38e7caf-efe8-42d3-85aa-0b11fe5d1450|✔️|✔️|✔️|
|chatID|String(ObjectID)|5be0aa3084b063292ffb6756|✔️|✔️|✔️|
|messageType|String (`TEXT`/`EMOTION`/`IMAGE`)|Text|✔️|✔️|✔️|
|messageContent|String (zwischen 0 und 5000 Zeichen)|Hallo Welt|✔️|✔️|❌|
|messageSubject|String (zwischen 0 und 100 Zeichen)|Wichtige Nachricht|❌|✔️|❌|
|messageEmotion|String (Einer der unten aufgehühren Werte)|SUCCESS|❌|✔️|❌|

Ein Json könnte folgendermaßen aussehen:

`{
	"sessionid": <sessionid>,
	"status": "ADD_CHAT_MESSAGE",
	"chatID": <chatID>,
	"messageType": "EMOTION",
	"messageContent": "Hey Patrick, komm schnell, gleich startet das Fussballspiel",
	"messageSubject": "Komm SCHNELL!",
	"messageEmotion": "HURRY"
}`

## Antwort
Der Server antzwortet nun z.B. mit folgender Antwort

* 	`{
		"id": "5be191680ab4e53cc82294f5",
		"personA": "5be0b0a284b063292ffb7160",
		"personB": "5be0a9d584b063292ffb66cf",
		"partnerUsername": "pa.kempf",
		"creationDate": "2018-11-06T14:04:40.491",
		"messages": [{
				"sender": "5be0b0a284b063292ffb7160",
				"creationDate": "2018-11-26T14:21:56",
				"type": "EMOTION",
				"content": "Hey Patrick, komm schnell, gleich startet das Fussballspiel",
				"subject": "Komm SCHNELL!",
				"emotion": "HURRY"
			}
		]
	}
}`  
Die Rückgabe ist die selbe wie bei `GET_CHAT`, ein Chat Objekt mit der neuen Nachricht darin.  
Zusätzlich bei einem Bildupload wird folgende Nachricht zurückgegeben:  
`{
	"status": "OK_IMAGE",
	"imageID":"5c348d8eaf4c1b2274a99309"
}`  
Diese Nachricht wird benötigt, um Die Bilddatei hochzuladen. Im Feld [Dateien](Dateien) finden Sie weitere Infos zum Bildupload.  
* 	`{
		"status": "CHAT_MESSAGE_CONTENT_TOO_LONG",
		"description": "The chat message content was over 5000 characters long"
}`  
Die Nachricht war länger als 5000 Zeichen.
* 	`{
		"status": "WRONG_CHAT_ID",
		"description": "The syntax of the chat-ID was not correct"
}`  
Die ID des Chats dem die Nachricht hinzugefügt werden soll, war keine korrekte ID (MongoDB ObjectID).
* 	`{
		"status": "NO_CHAT_FOUND",
		"description": "No corresponding chat to the chat-ID was found"
}`  
Es wurde kein Chat zu der ID gefunden.
* 	`{
		"status": "CHAT_PARTNER_NOT_FOUND",
		"description": "No corresponding chat partner to the chat-ID was found"
}`  
Der Partner für diesen Chat wurde nicht gefunden. Vielleicht wurde er gelöscht.
* 	`{
		"status": "CHAT_MESSAGE_SUBJECT_TOO_LONG",
		"description": "The chat message subject was too long"
}`  
Der Betreff der Nachricht war länger als 100 Zeichen.
* 	`{
		"status": "CHAT_MESSAGE_TYPE_INVALID",
		"description": "The chat message type doesn't match the specification"
}`  
Der Typ der Nachricht entspricht nicht einem der vorgegebenen Werte.
* 	`{
		"status": "CHAT_MESSAGE_EMOTION_NOT_SET",
		"description": "The chat message emotion was not set"
}`  
Die Emotion der Nachricht wurde nicht gesetzt.