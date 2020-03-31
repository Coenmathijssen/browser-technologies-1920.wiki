# 1. Kleuren
Ik heb voor het gehele design gekozen voor een zwartwit kleurenpalet. Alleen de radio buttons met betrekking hebben een kleur. Deze komt echter pas wanneer je het hebt aangeklikt, waardoor er nooit een probleem zal ontstaan. Daarnaast heb ik gekozen voor kleuren met een goed contrast. Dit is allemaal goed zichtbaar met een kleurenblind test.

# 2. Afbeeldingen uit.
Al mijn afbeeldingen zijn svg's. Deze worden dus in de HTML geladen en kunnen nooit voor een probleem zorgen. Als ze op één of andere manier toch niet laden, heb ik er een alt-text voor neergezet.

# 3. Geen muis
Zonder muis kan je overal doorheen tabben en heb ik een :focus gegeven.

# 4. Custom fonts
Ik heb voor mijn fonts alleen gebruik gemaakt van web safe fonts, zodat deze altijd zullen laden. Gebeurt dat op de één of andere reden toch niet, dan heb ik fallback fonts gedeclareerd.

```css
h1, h2, h3, h4, h5, h6 {
  font-family: catamaran, arial, sans-serif;
}

p, label {
  font-family: quicksand, arial, sans-serif;
}
```

# 5. Langzaam internet
De website is enorm light-weight en maakt alleen gebruik van svg's. Deze zijn niet groter dan een aantal kb. Ik verwacht dus dat niemand enorme problemen zal hebben, los van dat het wat langer duurt. Ik had graag een melding willen tonen dat de website aan het laden is na een aantal seconden. Zodat de gebruiker op de hoogte blijft van wat er gebeurd. Helaas heb ik hier geen tijd meer voor gehad.

# 6. Geen Javascript
De kern functionaliteit heb ik server-side afgehandeld. De website blijft dus prima functioneren zonder Javascript. Het enige nadeel is dat je geen live veranderingen doorgevoerd ziet komen. Wel als je de pagina opslaat.

# 7 & 8. Cookies en localstorage uit.
Hier maakt mijn website geen gebruik van, dus hier heeft de gebruiker ook geen last van.
