# Verschillende interacties
Er zijn verschillende klik events gemaakt met JavaScript. Over het algemeen heb ik deze klik events gemaakt met een HTML ```<button>``` en het onderstaande stukje JavaScript.

```Javascript
document.querySelector('.knopdiedefunctietriggert').onclick = function() {
   // doe iets
}
```

Hiermee voeg ik 9 van de 10 keer een class toe aan een element en heb ik met CSS de animaties gedaan. Hieronder leg ik in detail hoe ik alle interactie heb laten werken.
Uitleg hierover komt nog.
# Animaties
Zoals ik al eerder heb vermeld heb ik alle animaties met CSS gedaan. Dit heb ik vaak zo gedaan met de CSS

```css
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
```

## Budget tip melding
> Deze animatie werkt in samenwerking met CSS & JavaScript

![Budget tip melding](https://i.gyazo.com/b972f5d7d4b7981c6c969c3e625cedd2.gif)

<details>
    <summary>De CSS</summary>

> Uitleg over de code is aangegeven tussen de regels met /* hier staat mijn code */

```css

/*  Als de class ".wiggle" is toegevoegd worden de keyframes hieronder getriggerd */
#sideBar #tipalert.wiggle {
    opacity: 1;
    animation: shake 0.82s cubic-bezier(.36,.07,.19,.97) both;
    transform: translate3d(0, 0, 0);
    backface-visibility: hidden;
    perspective: 1000px;
}

// De keyframes om de melding te laten schudden
@keyframes shake {
  10%, 90% {
    transform: translate3d(-1px, 0, 0);
  }

  20%, 80% {
    transform: translate3d(2px, 0, 0);
  }

  30%, 50%, 70% {
    transform: translate3d(-4px, 0, 0);
  }

  40%, 60% {
    transform: translate3d(4px, 0, 0);
  }
}

```

</details>


<details>
    <summary>De JavaScript</summary>

> Alles voor deze tekens: "//" is uitleg over mijn code

```javascript
// Er wordt geteld hoeveel waarde t.o.v. jouw en het gemiddelde in de min vallen
if(tipCount.innerHTML > 0) {
    // Om de .wiggle class elke keer eerst weg te halen en terug te laten komen heb ik een "setTimeout" toegevoegd
    setTimeout(function() {
        // voeg de class "wiggle" toe
        tipCount.className = 'wiggle';
    }, 200);
    // Als je klikt op dit element gaat de side bar open
    tipCount.onclick = function() {
        document.getElementById('sideBar').classList.toggle('open')
    }
}
```
</details>