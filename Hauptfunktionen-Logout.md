# Logout
Hier kann man sich ausloggen. Dabei wird die SessionID und die GeräteID serverseitig gelöscht!

## Parameter
Folgende Parameter müssen bearbeitet werden:

|**Name**|**Typ**|**Beispielwert**|
|-|-|-|
|sessionid|String (UUID)|e38e7caf-efe8-42d3-85aa-0b11fe5d1450|

Folgendes JSON muss gesendet werden

`{
	"sessionid": <sessionid>,
	"status": "LOGOUT"
}`


## Antwort
Der Server antzwortet nun z.B. mit folgender Antwort

* 	`{
    	"status": "OK_LOGOUT"
	}`  
Nach dem Logout sind alle Verbindungen zum Server geschlossen!! Alle Websockets müssen neu geöffnet werden!