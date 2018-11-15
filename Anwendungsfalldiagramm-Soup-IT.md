## Anwendungsfalldiagramm

![anwenungsfall](https://user-images.githubusercontent.com/43879315/48561755-f2512780-e8f0-11e8-8f2c-ce7bfd377475.png)

## Anwendungsfallbeschreibungen


|Name|   |  
|---|---|
|Kurzbeschreibung   |   |   
|Akteure   |   |   
|Auslöser   |   |  
|Vorbedingungen   |   | 
|Eingehende Informationen   |   | 
|Ergebnis(se)   |   | 
|Ablauf   |   | 
|Alternativen   |   |
|Offene Punkte   |   | 
|Änderungshistorie   |15.11.2018   | 
|Sonstiges, Anmerkungen   |   | 

 Lieblingsfarbe eingeben (UC 2)
 Der Akteur teilt dem Skill seine Lieblingsfarbe mit. Der Akteur sagt
z.B. 'Meine Lieblingsfarbe ist blau.'. Die Lieblingsfarbe wird zur
späteren Verwendung gespeichert.
 User
Auslöser Der Akteur sagt dem Skill seine Lieblingsfarbe. Der Akteur sagt z.B.
'Meine Lieblingsfarbe ist blau.'.
Vorbedingungen keine
Eingehende Informationen Lieblingsfarbe
Ergebnis(se) Die Lieblingsfarbe wird gespeichert (aktuell nur in einer lokalen
Variable). Der Skill wiederholt zur Bestätigung die Lieblingsfarbe.
Ablauf 1. Äußerung analysieren
2. Farbe in Äußerung finden
3. Lieblingsfarbe speichern
4. Lieblingsfarbe zur Kontrolle ausgeben
Alternativen 3a Reprompt Message (Akteur erinnern seine Lieblingsfarbe zu
nennen)
Offene Punkte persistente Speicherung der Lieblingsfarbe
Änderungshistorie 22.10.2018 erstellt - Socher
Sonstiges, Anmerkungen