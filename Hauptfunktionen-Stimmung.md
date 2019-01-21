# Stimmung
User und Projekte besitzen Stimmungen.  
Diese sind wie folgt aufgebaut:  
- **polarity**: Gibt an ob der Nutzer / das Projekt eher schlecht, neutral oder gut gelaunt ist
- **subjectivity**: Gibt an ob der Nutzer / das Projekt eher sachlich und objektiv oder meinungsorientiert und subjektiv redet
  
Ein JSON in einem User oder Projekt kann folgendermaßen aussehen:  
`"sentiment": {
	"polarity": "NEUTRAL",
	"subjectivity": "OBJECTIVE"
}`  
  
Für die Polarität stehen folgende Werte zur Verfügung:  
- POSITIVE
- NEUTRAL
- NEGATIVE  
- UNKNOWN  
  
Für die Subjektivität stehen folgende Werte zur Verfügung:
- SUBECTIVE
- OBJECTIVE
- UNKNOWN  
