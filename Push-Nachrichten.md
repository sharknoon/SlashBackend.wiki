# Push Nachrichten
Als Push-Dienstleister nehmen wir Pushy, dort kann man bis zu 100 Geräte Gratis und ohne Limit registrieren.  
  
https://pushy.me/  
  
Um Pushy in Android zu integrieren, gibt es eine sehr ausführliche Dokumentation:  
  
https://pushy.me/docs/android/get-sdk  
  
Den ersten Schritt dieser Anleitung "Create a App" könnt ihr ignorieren, dies ist bereits meinerseits erledigt.
Ignoriert mal die Topics dort, diese sind für uns erstmal irrelevant, sie sind zur Verbreitung von Nachrichten an alle, wie z.B. News. 
Wie ihr hier schon lesen könnt, gibt es eine Nachricht, die ihr vom Server bekommt:  
  
https://pushy.me/docs/android/parse-notification-data  

Diese Nachricht ist natürlich nicht `message: "Hello world"` sondern folgende Nachricht:    
  
|**Name**|**Typ**|**Beispielwert**|**`NEW_CHAT_MESSAGE`**|**`NEW_PROJECT_MESSAGE`**|**`BAD_PROJECT_SENTIMENT`**|
|-|-|-|-|-|-|
|status|String|`BAD_PROJECT_SENTIMENT`|✔️|✔️|✔️|
|id|String(ObjectID)|5be0aa3084b063292ffb6756|✔️|✔️|✔️|
|type|String (`TEXT`/`EMOTION`/`IMAGE`)|TEXT|✔️|✔️|❌|
|from|String|daHipp|✔️|✔️|✔️|
|content|String/Object|Wichtige Nachricht|✔️|✔️|❌|
    
## Status
* `NEW_CHAT_MESSAGE`
* `NEW_PROJECT_MESSAGE`  
* `BAD_PROJECT_SENTIMENT`  
Jeweils für eine neue Projektnachricht, Chatnachricht und falls die Projektstimmung sinkt.  
  
## ID
Die `id` gibt die ID des Projektes oder des Chats an. Dies kann nützlich sein, wenn der Benutzer auf die Notification tippen möchte und erwartet, dass der Chat sich daraufhin öffnet.  
  
## Typ
Es gibt folgende Typen (NUR für neue Chat oder Projektnachrichten:  
* `TEXT`  
Ganz normaler Chat-Text
* `EMOTION`  
Ein Template mit voreingestellter Absicht wie z.B. Wichtigkeit, Kritik, Info, usw...  
* `IMAGE`  
Ein Bild, z.B. ein Meme aus einem Meme-Generator  
  
## FROM
Der Absender (`from`) gibt den Namen des Projektes/ des Absenders oder des Problemprojektes wieder. Bsp: `from: "daHipp"`  
  
## CONTENT  
Der Inhalt (`content`) sieht folgendermasen aus:  
* `type: "TEXT"`  
Der Inhalt ist ein String. Bsp: `content: "Hello Team 3"`  
* `type: "EMOTION"`  
Der Inhalt ist ein Objekt. Dieses Objekt besitzt ein Schlüssel namens `category`, `subject` und `message`. Wie bereits hier besprochen https://kp2.in.htwg-konstanz.de/jira7/browse/AUWS18S1T3-43 sind die Kategorien wie folgt:  
  
|**Kategorie**|**Wert**|
|-|-|
|Erfolg|`"SUCCESS"`|
|Zustimmung|`"OK"`|
|Information|`"INFO"`|
|Frage|`"QUESTION"`|
|Benötigte Hilfe|`"HELP"`|
|Dringend|`"HURRY"`|
|Kritik|`"CRITICISM"`|
|Unverständnis|`"INCOMPREHENSION"`|  
  
Der Betreff und die Nachricht sind entsprechende Strings.  
  
Beipiel:  
`"content": {
	"subject": "Wichtige Nachricht von XYZ",
	"message": "Schnell, komm zu abc, XYZ hat dir etwas wichtiges mitzuteilen",
	"category": "HURRY"
}
`

* `type: "IMAGE"`  
Der Inhalt ist eine ID. Dieses Bild kann nun wie im Chat heruntergeladen werden. Siehe [Dateien](Dateien)
  
---  
  
## Beispiel  
Ein Beispiel kann folgendermaßen aussehen:  
`{
	"from": "sharknoon",
	"type": "EMOTION",
	"content": {
		"subject": "Wichtige Nachricht von XYZ",
		"message": "Schnell, komm zu abc, XYZ hat dir etwas wichtiges mitzuteilen",
		"category": "HURRY"
	},
	"status": "NEW_CHAT_MESSAGE"
}`