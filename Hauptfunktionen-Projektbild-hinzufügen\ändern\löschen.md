# Projektbild hinzufügen/ändern/löschen  
Hier kann das Projektbild hinzugefügt / geändert / gelöscht werden.

## Parameter
Folgende Parameter müssen bearbeitet werden:

|**Name**|**Typ**|**Beispielwert**|
|-|-|-|
|sessionid|String (UUID)|e38e7caf-efe8-42d3-85aa-0b11fe5d1450|
|projectID|String (ObjectID)|5be0a9d584b063292ffb66cf|
|remove|boolean|false|
  
Soll das Projektbild entfernt werden, so ist der Wert `remove` auf true zu setzen. In diesem Fall bekommt der Client ein Status `OK` zurück. Andernfalls eine Imageresponse mit der ID des zukünftigen Bildes, welches es erlaubt, ein Bild hochzuladen.

Folgendes JSON muss gesendet werden

`{
	"sessionid": <sessionid>,
	"status": "MODIFY_PROJECT_IMAGE",
	"projectID": <projectID>,
	"remove": <remove>
}`


## Antwort
* 	`{
	"status": "OK"
	}`  
Das löschen des Bildes hat einwandfrei gelappt.
*	`{
	"status": "OK_IMAGE",
	"imageID":"5c348d8eaf4c1b2274a99309"
	}`  
Der Bildupload kann beginnen, siehe [Dateien](Dateien).
* 	`{
		"status": "NO_PROJECT_FOUND",
		"description": "No project with the specified id was found"
	}`  
Diese Fehlermeldung kommt zurück, wenn kein Projekt mit dieser ID gefunden wurde.