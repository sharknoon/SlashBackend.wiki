
***
# Anmeldung
Hier können sich bestehende Nutzer anmelden. Zum Anmelden ist der Benutzername oder die E-Mailadresse und das Passwort erfolderlich.
## Parameter
Folgende Parameter müssen bearbeitet werden:

|**Name**|**Typ**|**Beispielwert**|
|-|-|-|
|usernameOrEmail|String|Sharknoon|
|password|String|blub123|
|deviceID|String|a6345d0278adc55d3474f5|

Diese müssen in folgendes JSON eingetragen werden

`{
	usernameOrEmail: <usernameOrEmail>,
	password: <password>,
	deviceID: <deviceID>
}`

## Senden
Dieses JSON muss an folgende Adresse gesendet werden:

> wss://sharknoon.de/slash/login

Um die Anmeldung direkt zu testen und das senden einfacher zu machen, einfach das Slash Backend Tool aufrufen und dort das JSON abschicken

> https://sharknoon.de/slash/

Selbstverständlich kann das JSON auch über jeden anderen beliebigen Websocket Client abgeschickt werden.

## Antwort
Der Server antwortet nun mit einer der folgenden Antworten

*  `{
	"status": "OK",
	"message": "Successfully logged in",
	"sessionid":  <sessionID>,
	"userID": <userID>
}`  
Die Anmeldung wurde erfolgreich abgeschlossen. **Achtung!** hier wird eine Session-ID mit übergeben. Diese muss gespeichert werden und bei jeder zukunftigen Anfrage mitgeschickt werden, um zu verifizieren, dass man sich bereits angemeldet hat. Zudem wird eine User-ID des angemeldeten Benutzers mitgegeben. Diese kann verwendet werden, um z.B. bei der Suche nach Benutzern sich selbst heraus zu filtern.
* `{
	"status": "MISSING_DEVICE_ID",
	"message": "The deviceID for this device is missing"
}`  
Die Geräte-ID ist nicht engegeben oder leer.  
* `{
	"status": "USER_ALREADY_LOGGED_IN",
	"message": "The requested user is already logged in"
}`  
Der Benutzer ist bereits über diese Session angemeldet. Ein mehrfaches Anmelden ergibt keinen Sinn und wird aus Sicherheitsgründen beglockt.
* `{
	"status": "USER_DOES_NOT_EXIST",
	"message": "The requested user does not exist"
}`  
Der Benutzer, also entweder der Benutzername oder die E-Mail-Adresse, existiert nicht.
* `{
	"status": "WRONG_PASSWORD",
	"message": "The entered password is not correct"
}`  
Das eingegebene Passwort ist nicht korrekt.