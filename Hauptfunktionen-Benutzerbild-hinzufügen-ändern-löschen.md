# Benutzerbild hinzufügen/ändern/löschen  
Hier kann das eigene Benutzerbild hinzugefügt / geändert / gelöscht werden.

## Parameter
Folgende Parameter müssen bearbeitet werden:

|**Name**|**Typ**|**Beispielwert**|
|-|-|-|
|sessionid|String (UUID)|e38e7caf-efe8-42d3-85aa-0b11fe5d1450|
|remove|boolean|false|
  
Soll das Benutzerbild entfernt werden, so ist der Wert `remove` auf true zu setzen. In diesem Fall bekommt der Client ein Status `OK` zurück. Andernfalls eine Imageresponse mit der ID des zukünftigen Bildes, welches es erlaubt, ein Bild hochzuladen.

Folgendes JSON muss gesendet werden

`{
	"sessionid": <sessionid>,
	"status": "MODIFY_USER_IMAGE",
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