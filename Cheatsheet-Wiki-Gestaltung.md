Auf diese Seite gehört das, was uns bei der Gestaltung der Wikiseite geholfen hat, also eine Sammlung an Tipps.

## Inhalt

   [Bilder einfügen](#bilder-einfügen)  
   [Code einfügen](#code-einfügen)  
   [Inhaltsverzeichnis für Wikiseite erstellen](#inhaltsverzeichnis-für-wikiseite-erstellen)  

## Bilder einfügen

Um ein Bild einzufügen, muss man es per Drag & Drop in ein neues Issue hineinziehen (man muss dafür nicht wirklich ein neues Issue erstellen und ein Kommentarfeld unter den Issues geht genauso gut). Von dort kann man nun den Link kopieren und in die Wikiseite einfügen.

Möchte man die Größe verändern, ändert man den automatisch generierten link von 
    
    ![dateiname](linktext)

zu

    <img src="linktext" width="250">
  
## Code einfügen

Um Code schöner darzustellen, muss man jede Zeile mit 4 Leerzeichen einrücken. Syntax Highlighting geht mit 

    ```java
     (... um vier Leerzeichen eingerückter Code... )
    ```

## Inhaltsverzeichnis für Wikiseite erstellen

Eine Verlinkung auf die Überschrift Header schreibt man so:

    ## Inhaltsverzeichnis

    [Header](#header)
    
Auf der rechten Seite wird immer alles kleingeschrieben und Leerzeichen werden mit "-" ersetzt.

Man kann sich das Inhaltsverzeichnis auch online generieren lassen: 
[https://ecotrust-canada.github.io/markdown-toc/](https://ecotrust-canada.github.io/markdown-toc/)

Wenn man die Liste ohne die Punkte haben möchte, sondern eine Zeile unter der anderen (ohne Abstand), muss man drei Leerzeichen an den Anfang und zwei Leerzeichen ans Ende jeder Zeile des Inhaltsverzeichnisses setzen.