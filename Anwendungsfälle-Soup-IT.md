## Anwendungsfalldiagramm

![anwendungsfall](https://user-images.githubusercontent.com/43879315/48561755-f2512780-e8f0-11e8-8f2c-ce7bfd377475.png)

## Anwendungsfallbeschreibungen


|Name|Soup-IT einrichten   |  
|---|---|
|Kurzbeschreibung   |  Der Akteur soll einmalig beim ersten mal verschiedene Nutzer und default Werte setzen können, die gespeichert werden, wie z.B. Allergien die Nutzer 1 hat oder dass Nutzer 2 Vegetarier ist und Emil heißt. |   
|Akteure   |  User |   
|Auslöser   |  Erstes Starten der App |  
|Vorbedingungen   | keine  | 
|Eingehende Informationen   |  Default-Werte und Nutzer-Profile | 
|Ergebnis(se)   | Mehrere Nutzer mit eigenen Default-Werte  | 
|Ablauf   |  1. Name des Nutzers wird abgefragt 2. Äußerung wird analysiert und gespeichert 3. Default Werte werden einzeln abgefragt und gespeichert| 
|Alternativen   |  keine |
|Offene Punkte   |  keine | 
|Änderungshistorie   |15.11.2018 erstellt - Julia & Philipp & Valentin  | 
|Sonstiges, Anmerkungen   | Einstellbare Werte sind zurzeit Personenzahl, Gesprächigkeit, Essgewohnheiten, Allergien.  | 



|Name|Zutatenliste nennen   |  
|---|---|
|Kurzbeschreibung   |  Der Akteur sagt Alexa seine vorhandenen Zutaten. Diese werden in einer Liste gespeichert, auch ihre Menge ist wichtig. Z.B. Ich habe 3 Karotten und 192 Kartoffeln  |   
|Akteure   | User  |   
|Auslöser   | Der Akteur sagt ich habe ...  |  
|Vorbedingungen   |  keine | 
|Eingehende Informationen   |  Die vorhandenen Zutaten | 
|Ergebnis(se)   | Eine Liste mit vorhandenen Zutaten  | 
|Ablauf   |  1. Äußerung analysieren 2. Zutaten auf Liste schreiben | 
|Alternativen   |  keine |
|Offene Punkte   | keine  | 
|Änderungshistorie   |15.11.2018 erstellt - Julia & Philipp & Valentin  | 
|Sonstiges, Anmerkungen   | keine  | 

|Name|Rezeptvorschläge bekommen   |  
|---|---|
|Kurzbeschreibung   | Der Akteur bekommt Rezepte ausgegeben die zu seinen vorhandenen Zutaten passen. Z.B hat er Kartoffeln und daher wird unter anderem die Kartoffelsuppe für ihn ausgegeben  |   
|Akteure   |  User |   
|Auslöser   |  Der Akteur sagt Vorschläge |  
|Vorbedingungen   | Vom Akteur genannte Zutaten  | 
|Eingehende Informationen   | keine  | 
|Ergebnis(se)   | keine  | 
|Ablauf   | 1. Vorhandene Zutaten werden ausgelesen 2. Rezepte mit Zutaten abgleichen und passende raussuchen 3. Liste mit Rezepten ausgeben  | 
|Alternativen   | keine  |
|Offene Punkte   |  keine | 
|Änderungshistorie   |15.11.2018 erstellt - Julia & Philipp & Valentin  | 
|Sonstiges, Anmerkungen   |  keine | 

|Name|Rezept auswählen   |  
|---|---|
|Kurzbeschreibung   |  Der Akteur wählt sein ausgewähltes Rezept aus einer Liste von Rezepten aus. Das Rezept wird gespeichert. Z.B Kartoffelsuppe |   
|Akteure   |  User |   
|Auslöser   | Der Akteur sagt den Namen des Rezepts  |  
|Vorbedingungen   |  Liste an Rezepten | 
|Eingehende Informationen   | Das zu speichernde Rezept  | 
|Ergebnis(se)   | Ausgewähltes Rezept ist gespeichert  | 
|Ablauf   |  1. Äußerung analysieren 2. Das Rezept wird gespeichert | 
|Alternativen   |  keine |
|Offene Punkte   | keine  | 
|Änderungshistorie   |15.11.2018 erstellt - Julia & Philipp & Valentin  | 
|Sonstiges, Anmerkungen   | keine  | 

|Name|Zutaten auf Einkaufsliste setzen   |  
|---|---|
|Kurzbeschreibung   | Der Akteur kann Zutaten auf seine in Alexa schon integrierte Einkaufsliste setzen.Z.B. "Setz Karotten auf die Einkaufsliste"  |   
|Akteure   | User  |   
|Auslöser   |  Der Akteur sagt "setz Zutat auf Einkaufsliste" |  
|Vorbedingungen   | Rezept ist gespeichert  | 
|Eingehende Informationen   |  Zutat die auf Einkaufsliste gesetzt wird | 
|Ergebnis(se)   |  Zutat ist auf der Einkaufsliste | 
|Ablauf   | 1. Äußerung analysieren 2. Zutat auf Einkaufsliste setzten  | 
|Alternativen   |  keine |
|Offene Punkte   | keine  | 
|Änderungshistorie   |15.11.2018 erstellt - Julia & Philipp & Valentin   | 
|Sonstiges, Anmerkungen   | keine  | 

|Name|Zubereitung beginnen   |  
|---|---|
|Kurzbeschreibung   |  Man beginnt die Zubereitung des ausgewählten Rezepts |   
|Akteure   |  User |   
|Auslöser   |  Akteur sagt "Start" |  
|Vorbedingungen   |  Ein ausgewähltes Rezept | 
|Eingehende Informationen   | keine  | 
|Ergebnis(se)   |  keine | 
|Ablauf   | 1. Der erste Zubereitungsschritt wird wiedergegeben  | 
|Alternativen   |  keine |
|Offene Punkte   | keine  | 
|Änderungshistorie   |15.11.2018 erstellt - Julia & Philipp & Valentin   | 
|Sonstiges, Anmerkungen   |  keine | 

|Name|Zubereitung abbrechen   |  
|---|---|
|Kurzbeschreibung   | Der Akteur kann die Zubereitung komplett abrechen  |   
|Akteure   | User  |   
|Auslöser   |  Der Akteur sagt "Abbruch" |  
|Vorbedingungen   |  keine | 
|Eingehende Informationen   |  keine | 
|Ergebnis(se)   |  Programm wird abgebrochen  | 
|Ablauf   | 1. Programm wird abgebrochen  | 
|Alternativen   |  keine |
|Offene Punkte   |  keine | 
|Änderungshistorie   |15.11.2018 erstellt - Julia & Philipp & Valentin   | 
|Sonstiges, Anmerkungen   |  keine | 

|Name|Hilfe   |  
|---|---|
|Kurzbeschreibung   | Der Akteur bekommt gesagt was seine derzeitigen Optionen sind z.B. Schritt wiederholen oder weiter  |   
|Akteure   | User  |   
|Auslöser   |  Der Akteur sagt "Hilfe" |  
|Vorbedingungen   | keine  | 
|Eingehende Informationen   | keine  | 
|Ergebnis(se)   | keine  | 
|Ablauf   | Wiedergabe der Optionen  | 
|Alternativen   |  keine |
|Offene Punkte   | keine  | 
|Änderungshistorie   |15.11.2018 erstellt - Julia & Philipp & Valentin  | 
|Sonstiges, Anmerkungen   |  keine | 

|Name|Musik   |  
|---|---|
|Kurzbeschreibung   | Der Akteur kann während dem Kochen Musik hören, z.B. während Vorgängen die länger dauern wie Kartoffeln schälen  |   
|Akteure   |  User |   
|Auslöser   | Der Akteur sagt "Musik" |  
|Vorbedingungen   |  keine | 
|Eingehende Informationen   |  Art der Musik | 
|Ergebnis(se)   | Musik wird abgespielt | 
|Ablauf   | 1. Äußerung analysieren 2. Gewünschte Musik abspielen | 
|Alternativen   |  keine |
|Offene Punkte   |  keine | 
|Änderungshistorie   |15.11.2018 erstellt - Julia & Philipp & Valentin  | 
|Sonstiges, Anmerkungen   | keine  | 

