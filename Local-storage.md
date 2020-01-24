# Hoe werkt dit?
Als de gebruiker iets invoert in een invoer veld zal deze data opgeslagen worden in zijn browser voor een hele lange tijd (behalve als die gene zijn localstorage van zijn [browser wist](https://www.leadshook.com/help/how-to-clear-local-storage-in-google-chrome-browser/)). Zodra deze data beschikbaar is kun je die altijd ophalen met de volgende regel code:

```javascript
localStorage.getItem("naamvanelement")
``` 

# Hoe is dit toegepast?
Ik heb het zelf toegepast bij de formulieren die in het begin ingevuld moeten worden, ik haal de data op om het HTML input element aan te spreken en de "value" (ingevoerde waarde) hiervan te gebruiken.

```javascript
localStorage.setItem("leeftijd", document.getElementById("leeftijd").value);
```

De ingevoerde waarde haal ik pas op als de <button> is geklikt na het invullen van alle velden. Nu alle ingevoerde data is opgeslagen kan ik er altijd bij. Het eerste wat ik doe als de pagina geladen wordt is de ingevoerde waarde weer in te vullen met de laatste ingevoerde data met de onderstaande code:

```javascript
// Haalt de leeftijd op via localstorage
var leeftijd = localStorage.getItem("leeftijd");
// vervang de waarde van het invoer veld met de localstorage waarde
document.getElementById("leeftijd").value = leeftijd;
```

# Waarom is dit handig? (T.o.v. Session storage bijv.)
Zo hoeft de gebruiker als die veel later terug komt op de pagina niet opnieuw zijn berekeningen te maken en alles op nieuw in te vullen. Een session storage wordt tijdelijk opgeslagen (als de browser wordt afgesloten bijv) en is niet handig als de gebruiker later terug komt en zijn waardes aan wilt passen.

## Bronnen
[Stackoverflow](https://stackoverflow.com/questions/5523140/html5-local-storage-vs-session-storage)
[MDN webdocs](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)