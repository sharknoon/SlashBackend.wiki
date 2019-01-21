# Dateien hochladen und abfragen

## Datei herunterladen
Um Dateien herunterzuladen, muss die SessionID und der status `DOWNLOAD` angegeben werden. Die URL ist `wss:\\sharknoon.de/slash/file/{name}` wobei `{name}` der Name der angefragten Datei ist. Pro Datei muss eine neue Verbindung aufgebaut werden, damit mehrere Dateien parallel angefordert werden können.

`{
"sessionid":"15bda115-1bee-4eb6-a494-868dc05c3c1e",
"status":"DOWNLOAD"
}`

### Antwort
Bei Erfolg bekommt der Benutzer **binary** eine Datei, entweder ein gif, jpeg, png oder tif. 

Falls die Datei nicht existiert:

`{
"status":"FILE_NOT_FOUND",
"message":"There is no file for the given name!"
}`

## Datei hochladen
Um Dateien hochzuladen muss die ID der Datei bekannt sein. Diese bekommt man indem man z.B. über [Projektnachricht schreiben](Hauptfunktionen/Projektnachricht schreiben) oder [Chatnachricht schreiben](Hauptfunktionen/Chatnachricht schreiben) eine Bildnachricht schreibt.  
Um diese Datei hochzuladen, muss die URL `wss:\\sharknoon.de/slash/file/{name}` aufgerufen werden, wobei `{name}` die ID der Datei ist. Nun muss per **binary** eine Nachricht mit dem Bild gesendet werden.  

### Antwort
Erfolg:  
`{
	"status": "OK_FILE_UPLOAD"
}`  
  
Falls die ID nicht zum Upload freigegeben wurde: (verhindert SPAM)  
`{
	"status": "UPLOAD_NOT_ALLOWED",
	"message": "The file upload has not been granted, use e.g. the send image function in the chat!"
}`  
Falls ein interner Fehler aufgetreten ist:  
`{
	"status": "ERROR_FILE_UPLOAD",
	"message": "An unexpected error occurred during the upload"
}`  