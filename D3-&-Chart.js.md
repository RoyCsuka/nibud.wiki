# D3
## Update functie (struikelpunt)
De rede waarom ik geen D3 heb ik gebruikt is vooral vanwege de update functie. Deze functie bezorgde mij ook al koppijn toen de zes weken in Leiden. De update functie is voor mij namelijk niet een logische functie omdat je ineens de complete volgorde veranderd van je svg elementen en ik weet ook nog niet heel goed wat alles doet. De logica mist bij mij dus nog.

## Gebruikte D3 functies
### Het gemiddelde berekenen
Om dit te berekenen heb ik .mean gebruikt binnen een loop. Deze functie zit lekker ingebakken in D3 en is erg fijn te gebruiken.

<details>
   <summary>Bekijk deze functie</summary>

> Uitleg over mijn code is aangegeven met: "//".

```javascript
// Een variabele die filtert en de waarde terug geeft in dit geval "kleding en schoenen". 
let kledingenschoenen = d.values.filter(d => d.Post == "kleding en schoenen");
// Ik loop door het bedrag van de variabele "kledingenschoenen" heen en met de "d3.mean" bereken ik het gemiddelde
d3.mean(kledingEnSchoenen.map(d => d.Bedrag));
```
</details>

### Nest()
<details>
  <summary>Om mijn data te nesten op soort "Huishouden" heb ik deze functie gebruikt:</summary>

```javascript
function groupMainData(source) {
    let transformed =  d3.nest()

        .key(function(d) { return d.Huishouden; })
        .entries(source);

    return transformed
}
```
</details>

Met deze geneste data krijg je de onderstaande resultaten te zien:

![geneste data](https://i.gyazo.com/27d10af3d33f5a90849d681dea903bbd.png)

> Deze data komt ook weer terug als de gebruiker zijn huidige leefsituatie in moet vullen:

![uitwerking geneste data](https://raw.githubusercontent.com/RoyCsuka/assets/master/NIBUDkeyvaluedata.png)

# Chart.js
[Bekijk hier de library](https://www.chartjs.org/)
## Waarom Chart.js?
Dit is een JavaScript library net zoals D3 en ik weet voor mezelf dat dit een betere library is om mee om te gaan. Met deze library heb ik binnen een paar dagen iets moois gebouwd en goed begrepen hoe het allemaal werkt.
### Leesbaarheid
Als je kijkt naar de code van de library zul je zien dat het makkelijker leesbaar is dan D3:
<details>
   <summary>Het creeeren van alleen de bar chart:</summary>


> Uitleg over mijn code is aangegeven met: "//".

```javascript
    // Zero state bar chart & Settings of the bar chart -----------------
    var subCat = new Chart(barChart, {
        // Geef aan wat voor datavisualisatie je nodig hebt
        type: 'bar',
        // De data
        data: {
            // Er worden vier labels aangemaakt op de X-as
            labels: ['', '', '', ''],
            datasets: [{
                // Eerste dataset met 1 label, kleur met de dikte van de bar
                label: '',
                backgroundColor: '#E36B0A',
                barThickness: 55,
                data: [8,8,8,8]
            }, {
                // Tweede dataset met 1 label, kleur met de dikte van de bar
                label: '',
                backgroundColor:'#A2A2A2',
                barThickness: 55,
                data: [8,8,8,8]
            }]
        }
    });
```
</details>

<details>
   <summary>Het toevoegen van de opties voor de bar chart</summary>
Na het aanmaken van de bar chart met de bijhorende datasets kun je nog opties toevoegen. De onderstaande opties heb ik toegevoegd.


> Uitleg over mijn code is aangegeven met: "//".

```javascript
        options: {
            scales: {
                // Het instellen van de X as
                xAxes: [{
                    gridLines: {
                        // De X as heeft nu geen gridlijnen meer op de achtergrond
                        display:false
                    }
                }],
                yAxes: [{
                    ticks: {
                        // De Y begint bij 0 en heeft een maximale waarde van 350
                        max: 350,
                        beginAtZero: true
                    },
                    // De Y as heeft nu geen gridlijnen meer op de achtergrond
                    gridLines: {
                        display:false
                    }
                }]
            },
            // Haalt de legenda weg (heb ik zelf neergezet met HTML & CSS
            legend: {
                display: false
            },
            tooltips: {
                callbacks: {
                    label: function(tooltipItem) {
                        return tooltipItem.yLabel;
                    }
                }
            }
        }
```

</details>

### Update functie
De update functie van Chart.js werkt ook erg fijn. Het enige wat je hoeft te doen is het element selecteren (de variabele "subCat" bijvoorbeeld) in een functie die pas getriggerd wordt als de bar chart veranderd moet worden. Alle waardes die ik opnieuw aanroep worden dan vervangen voor de nieuwe waardes.

<details>
   <summary>Bekijk de update</summary>


> Alles voor deze tekens: "//" is uitleg over mijn code

```javascript
        // Vervang de twee datasets die al bestaan binnen de variabele "subCat"
        // Haal localstorage items op (Ingevoerde data door de gebruiker)
        subCat.data.datasets[0].data = [localStorage.getItem("kledingenschoenen"),
        localStorage.getItem("inventaris"), localStorage.getItem("nietvergoedeziektekosten"), 
        localStorage.getItem("vrijetijdsuitgaven")]
        // De tweede dataset komt uit de database van het NIBUD
        subCat.data.datasets[1].data = reserveringsuitgavenValues[0]

        subCat.options.scales = {
            xAxes: [{
                // Update de X-as zijn breedtes en / of hoogtes
                display: true,
                gridLines: {
                    display: false
                }
            }],
            yAxes: [{
                // Update de Y-as zijn breedtes en / of hoogtes
                display: true,
                gridLines: {
                    display: false
                }
            }]
        };
        // Hiermee geef je aan dat de variabele "subCat" (de bar chart dus) geupdate moet worden met de nieuwe waarde
        subCat.update();
```