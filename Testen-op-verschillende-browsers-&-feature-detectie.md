# Testen op verschillende browsers
## Laptop
### Firefox v68, Windows 7
<img width="919" alt="Screenshot 2020-03-31 at 19 58 19" src="https://user-images.githubusercontent.com/43337909/78067481-15ba2c80-7397-11ea-95eb-e5358bd5edee.png">
Alles werkt naar behoren. Javascript kan volledig functioneren. Flex-box werkt helemaal en de fallbacks zijn niet nodig.

### Safari v7, macOS 10.9
<img width="677" alt="Screenshot 2020-03-31 at 21 03 14" src="https://user-images.githubusercontent.com/43337909/78067563-3d10f980-7397-11ea-90ca-183c3ac4eb29.png">
Bij deze versie van safari werkt flex-box wel, maar heel veel properties ervan niet. Daarom heb ik bij Safari (en IE11) besloten een fallback te maken. Wanneer properties van flex niet bestaan, zet ik de labels en inputs op display: block;. Dat doe ik als volgt:

```css
main div section.choose .fieldsets fieldset div.options div {
  display: block;
  width: 100%;
}

@supports(align-items: stretch) {
  main div section.choose .fieldsets fieldset div.options div {
    display: flex;
    align-self: stretch;
    width: 50%;
  }
}
```

Zo zorg ik ervoor dat wanneer een noodzakelijke flex property niet bestaat, ik alles netjes onder elkaar zet met een display block en een width van 100%. Hierdoor ontstaat wel een tweede probleem. Namelijk dat de fieldsets meer ruimte nodig hebben, omdat de opties niet meer naast elkaar staan. Dit heb ik dan weer als volgt opgelost:

```css
div.fieldsets {
  position: relative;
  display: block;
  min-height: 580px;
  overflow: hidden;
  border: solid 2px $semi-black;

  @supports(flex-wrap: wrap) {
    min-height: 350px;
  }
}
```

Deze oplossing is trouwens ook van toepassing bij IE11.

### Internet explorer v11, Windows 8.1
<img width="731" alt="Screenshot 2020-03-31 at 21 05 56" src="https://user-images.githubusercontent.com/43337909/78067885-c7595d80-7397-11ea-9985-2918de4a44b0.png">
Ook hierbij werken de properties van flex-box niet meer. De fallback van display: block; is hierbij dus ook toegepast. Ook ontstond hierbij een bug dat de inputs niet meer klikbaar zijn. Deze staan 'normaal' als volgt: 

```css
main div section.choose .fieldsets fieldset div.options input[type=radio] {
  opacity: 0;
}

input[type="radio"]#red:checked + label {
  border: solid 2px $semi-black;
  background-color: $red;
  color: $white;
}
```

Dit zorgt ervoor dat het hele label een border krijgt bij een klik. Bij IE11 werkt dit helaas niet. Deze browser heeft de input nodig om op te klikken. Daarom heb ik gekeken of er een @supports die dit op zou kunnen vangen. Ik kwam erachter dat position: sticky; hier perfect voor werkt. Dit support IE11 namelijk net niet. Dus kwam ik op de volgende fallback:
```css
main div section.choose .fieldsets fieldset div.options input[type=radio] {
  opacity: 1;
}

@supports(position: sticky) {
  main div section.choose .fieldsets fieldset div.options input[type=radio] {
    opacity: 0;
  }

  main div section.choose .fieldsets fieldset div.options div input[type=radio]:checked + label {
    border: solid 2px $semi-black;
  }
}
```

### Edge v16, Windows 10
<img width="912" alt="Screenshot 2020-03-31 at 21 11 07" src="https://user-images.githubusercontent.com/43337909/78067930-dcce8780-7397-11ea-83eb-06de81e137b9.png">
Alles werkt naar behoren. Alleen de animaties van de fieldset werkt niet. Deze gaat dus houterig van de één naar de ander. Dit komt omdat mijn transition niet goed werkt hierop. Verder is dit niet storend voor de gebruikservaring. Daarnaast verschijnt de tekst niet live in het shirt bij het typen. Gelukkig is dit ook niet echt een probleem. Als je hem opslaat en weer bekijkt, dan zijn alle veranderingen namelijk wel gewoon zichtbaar (wordt namelijk met EJS meegegeven). Hier heb ik dus geen fallback voor geschreven.

### Chrome v80, macOS X 10.14.6
<img width="912" alt="Screenshot 2020-03-31 at 21 11 07" src="https://user-images.githubusercontent.com/43337909/78067930-dcce8780-7397-11ea-83eb-06de81e137b9.png">
Alles werkt naar behoren. Maar dat lijkt me ook niet zo gek met de nieuwste chrome browser ;)

## Mobiel:
### Chrome v37, Moterola MotoG 2nd Gen, Android 5.0
![moterola_1](https://user-images.githubusercontent.com/43337909/78068236-56ff0c00-7398-11ea-9703-42aad811e616.png)
Alles werkt naar behoren. De fallback van flex-box is aanwezig.

### Chrome v80, OnePlus 7, Android 10
![oneplus](https://user-images.githubusercontent.com/43337909/78068411-a8a79680-7398-11ea-8066-07aa1bbe399a.jpeg)
Alles werkt naar behoren. Geen bugs.
