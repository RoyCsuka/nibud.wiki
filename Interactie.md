# Verschillende interacties
Er zijn verschillende klik events gemaakt met JavaScript. Over het algemeen heb ik deze klik events gemaakt met een HTML ```<button>``` en het onderstaande stukje JavaScript.
```JavaScript
document.querySelector('.knopdiedefunctietriggert').onclick = function() {
   // doe iets
}
```

Hiermee voeg ik 9 van de 10 keer een class toe aan een element en heb ik met CSS de animaties gedaan. Hieronder leg ik in detail hoe ik alle interactie heb laten werken.
Uitleg hierover komt nog.
# Animaties
Zoals ik al eerder heb vermeld heb ik alle animaties met CSS gedaan. Dit heb ik vaak zo gedaan met de CSS
```CSS
transition: all 0.7s ease-in-out;
``` 
property. Deze transition wordt dan getriggerd op het moment dat er iets veranderd bijvoorbeeld: als er een hover state of als er een class wordt toegevoegd zoals hieronder.
## Formulieren invullen
Hieronder een paar animaties met code en illustratie:
![Formulieren animatie](https://i.gyazo.com/7dd4e2aa28ce1f2bf4da647ee4ae8b7d.gif)

## Hover state line chart
![Line chart hover](https://i.gyazo.com/77608e73c8c9084525a0675a7fd9d67e.gif)
Wat er gebeurd:
Er zijn twee HTML elementen onder elkaar voor elk vlak: `<div>` en `<span>`

Voor de CSS heb ik voor een derde vlak gezorgd namelijk; span::before element. Dit om de achtergrond te vullen met een oranje vlak. 
De span zelf gebruik ik voor aan de zijkant een grijs randje te krijgen en de div is een ontzichtbaar element die klikbaar is en waar de :hover state op zit. Met CSS los ik het dan op deze manier op: 
```CSS
.lineChartMainCat > div:hover + span