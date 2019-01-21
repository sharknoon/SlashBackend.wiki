# Registrierung
Hier können sich neue Benutzer registrieren. Zum Registrieren ist ein Benutzername, eine E-Mail-Adresse und ein Passwort nötig.

## Parameter
Folgende Parameter müssen bearbeitet werden:

|**Name**|**Typ**|**Beispielwert**|
|-|-|-|
|username|String (1-20 Zeichen)|Sharknoon|
|email|String (Valider E-Mail String)|test@web.de|
|password|String|changeme|

Diese müssen in folgendes JSON eingetragen werden

`{
	username: <username>,
	email: <email>,
	password: <password>
}`

## Senden
Dieses JSON muss an folgende Adresse gesendet werden:

> wss://sharknoon.de/slash/register

Um die Registrierung direkt zu testen und das senden einfacher zu machen, einfach das Slash Backend Tool aufrufen und dort das JSON abschicken

> https://sharknoon.de/slash/

Selbstverständlich kann das JSON auch über jeden anderen beliebigen Websocket Client abgeschickt werden.

## Antwort
Der Server antwortet nun mit einer der folgenden Antworten

*  `{
	"status": "OK",
	"message": "Successfully registered"
}`  
Die Registrierung wurde erfolgreich abgeschlossen.
* `{
	"status": "USERNAME_ALREADY_REGISTERED",
	"message": "The specified username is already taken by another account. Please choose another one."
}`  
Der Benutzername ist bereits vergeben. Groß- und kleinschreibung wird nicht beachtet, z.B. Anna ist der gleiche Benutzername wie anna.
* `{
	"status": "EMAIL_ALREADY_REGISTERED",
	"message": "The specified email is already taken by another account. Please log in."
}`  
Die E-Mail-Adresse ist bereits registriert.
* `{
	"status": "WRONG_USERNAME",
	"message": "The specified username does not meet the specifications"
}`  
Der Benutzername ist entweder leer oder über 20 Zeichen lang.
* `{
	"status": "WRONG_EMAIL",
	"message": "The specified email does not meet the specifications"
}`  
Die E-Mail-Adresse ist nicht semantisch korrekt, z.B. könnte das @-Zeichen fehlen.
* `{
	"status": "ERROR",
	"message": "Could not register the user due to an unexpected error"
}`  
Dieser Fehler tritt nur auf, wenn serverseitig etwas schief geloffen ist wie z.B. die Datenbank nicht erreichbar ist.