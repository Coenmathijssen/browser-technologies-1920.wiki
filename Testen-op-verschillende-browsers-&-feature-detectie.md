# Testen op verschillende browsers
## Laptop
### Firefox v68, Windows 7
<img width="919" alt="Screenshot 2020-03-31 at 19 58 19" src="https://user-images.githubusercontent.com/43337909/78067481-15ba2c80-7397-11ea-95eb-e5358bd5edee.png">
Alles werkt naar behoren. Javascript kan volledig functioneren. Flex-box werkt helemaal en de fallbacks zijn niet nodig.

### Safari v7, macOS 10.9
<img width="677" alt="Screenshot 2020-03-31 at 21 03 14" src="https://user-images.githubusercontent.com/43337909/78067563-3d10f980-7397-11ea-90ca-183c3ac4eb29.png">
Bij deze versie van safari werkt flex-box wel, maar heel veel properties ervan niet. Daarom heb ik bij besloten een fallback te maken. Wanneer properties van flex niet bestaan, zet ik alle inputs + labels op display: block; 

### Internet explorer v11, Windows 8.1
<img width="731" alt="Screenshot 2020-03-31 at 21 05 56" src="https://user-images.githubusercontent.com/43337909/78067885-c7595d80-7397-11ea-9985-2918de4a44b0.png">
Ook hierbij werken de properties van flex-box niet meer. De fallback van display: block is hierbij toegepast. Ook ontstond hierbij een bug dat de inputs niet meer klikbaar zijn. Deze staan op opacity: 0;... 

### Edge v16, Windows 10
<img width="912" alt="Screenshot 2020-03-31 at 21 11 07" src="https://user-images.githubusercontent.com/43337909/78067930-dcce8780-7397-11ea-83eb-06de81e137b9.png">
Alles werkt naar behoren. Alleen de animaties van de fieldset werkt niet. Deze gaat dus houterig van de één naar de ander. Dit komt omdat mijn transition niet goed werkt hierop. Verder is dit niet heel storend voor de gebruikservaring. Daarnaast verschijnt de tekst niet live in het shirt bij het typen. Dit is niet echt een probleem. Als je hem opslaat en weer bekijkt, dan is dit wel het geval.

### Chrome v80, macOS X 10.14.6
<img width="912" alt="Screenshot 2020-03-31 at 21 11 07" src="https://user-images.githubusercontent.com/43337909/78067930-dcce8780-7397-11ea-83eb-06de81e137b9.png">
Alles werkt naar behoren. Maar dat lijkt me ook niet zo gek met de nieuwste chrome browser.

## Mobiel:
### Chrome v37, Moterola MotoG 2nd Gen, Android 5.0
![moterola_1](https://user-images.githubusercontent.com/43337909/78068236-56ff0c00-7398-11ea-9703-42aad811e616.png)
Alles werkt naar behoren. De fallback van flex-box is aanwezig.

### Chrome v80, OnePlus 7, Android 10
![oneplus](https://user-images.githubusercontent.com/43337909/78068411-a8a79680-7398-11ea-8066-07aa1bbe399a.jpeg)
Alles werkt naar behoren. Geen bugs.
