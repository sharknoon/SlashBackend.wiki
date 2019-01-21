# Chat anlegen und abrufen
Hier kann eine Chat-Nachricht an eine Person geschrieben werden. Anders als bei Projekten müssen diese nicht vorher erst angelegt werden, da es hier keine zusätzlichen Werte wie ein Bild, ein Name oder eine Beschreibung für den Chat gibt, sondern nur die ID des Partners angegeben werden muss.

## Parameter
Folgende Parameter müssen bearbeitet werden:

|**Name**|**Typ**|**Beispielwert**|
|-|-|-|
|sessionid|String (UUID)|e38e7caf-efe8-42d3-85aa-0b11fe5d1450|
|partnerUserID|String(UUID)|5be0aa3084b063292ffb6756|

Folgendes JSON muss gesendet werden

`{
	"sessionid": <sessionid>,
	"status": "GET_CHAT",
	"partnerUserID": <partnerUserID>
}`


## Antwort
Der Server antzwortet nun z.B. mit folgender Antwort

* 	`{
		"status": "OK_CHAT",
		"chat": {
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
Zurück kommt eine Chat-ID, die IDs der beiden Personen, der Benutzername des Partners, das Datum, wann der Chat erstellt wurde und eine Liste der Nachrichten. Der Chat wird erstellt, sollte er zwischen den beiden Teilnehmern nicht existieren, es ist also kein manuelles Erstellen des Chats notwendig. Da der Chat nicht direkt mit dessen ID angefordert wird, sondern mit der ID des Partners, muss die ID des Chats vorher nicht bekannt sein.  
* 	`{
		"status": "NO_USER_FOUND",
		"description": "No user with the specified id was found"
	}`  
Es wurde kein Benutzer mit diesem Benutzernamen gefunden. Es konnte kein Chat zurück gegeben werden.  
* 	`{
		"status": "WRONG_USER_ID",
		"description": "The specified userID doesn't conform to the right syntax"
	}`  
Es wurde kein Benutzer mit diesem Benutzernamen gefunden. Es konnte kein Chat zurück gegeben werden.  