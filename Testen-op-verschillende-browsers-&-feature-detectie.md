# Testen op verschillende browsers
## Lap/desktop
### Firefox v68, Windows 7
Alles werkt naar behoren. Javascript kan volledig functioneren. Flex-box werkt helemaal en de fallbacks zijn niet nodig.

### Safari v7, macOS 10.9 
Bij deze versie van safari werkt flex-box wel, maar heel veel properties ervan niet. Daarom heb ik bij besloten een fallback te maken. Wanneer properties van flex niet bestaan, zet ik alle inputs + labels op display: block; 

### Internet explorer v11, Windows 8.1
Ook hierbij werken de properties van flex-box niet meer. De fallback van display: block is hierbij toegepast. Ook ontstond hierbij een bug dat de inputs niet meer klikbaar zijn. Deze staan op opacity: 0;... 

### Edge v16, Windows 10
Alles werkt naar behoren. Alleen de animaties van de fieldset werkt niet. Deze gaat dus houterig van de één naar de ander. Dit komt omdat mijn transition niet goed werkt hierop. Verder is dit niet heel storend voor de gebruikservaring. Daarnaast verschijnt de tekst niet live in het shirt bij het typen. Dit is niet echt een probleem. Als je hem opslaat en weer bekijkt, dan is dit wel het geval.

### Chrome v80, macOS X 10.14.6
Alles werkt naar behoren. Maar dat lijkt me ook niet zo gek met de nieuwste chrome browser.

## Mobiel:
### Chrome v37, Moterola MotoG 2nd Gen, Android 5.0
Alles werkt naar behoren. De fallback van flex-box is aanwezig.

### Chrome v80, OnePlus 7, Android 10
Alles werkt naar behoren. Geen bugs.
