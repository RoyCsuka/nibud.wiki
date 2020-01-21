# Ophalen van data
Voor het ophalen van de data moet het Excel bestand eerst opgeslagen worden als CSV bestand. Dit bestand heb ik vervolgens proberen te converten naar een array met JavaScript alleen werkte rollup niet mee. Omdat dit mij te veel tijd en moeite koste. Om het te laten werken heb ik het CSV bestand omgezet naar JSON op [deze website](https://www.csvjson.com/csv2json). 

Nu heb ik lokaal de JSON files ingeladen met:

```import maincat from './nibud-maincat-dataset.json'```

```import maincat from './nibud-subcat-dataset.json'```

**Hieronder is het resultaat te zien als ik de twee import waardes console.log()**
![allebei de arrays](https://i.gyazo.com/e95cbce3c7a55500df59dd17780851d1.png)
![eerste array](https://i.gyazo.com/24539f7f17d52e46d0cfdf6f4ad9b850.png)

# Hoofdcategorieën maken
![eerste main categorie](https://i.gyazo.com/0958af1242d6f478788bac4e1636fa30.png)
![Cardsorting](https://i.gyazo.com/f9475727dd713f1e6fc61be21bc74d8b.jpg)
**Hulp links:**
http://bl.ocks.org/phoebebright/raw/3176159/
https://www.tjvantoll.com/2013/03/14/better-ways-of-comparing-a-javascript-string-to-multiple-values/

# De kosten bereken per hoofdcategorie
![Berekening kosten](https://i.gyazo.com/1475b07c044cfcb56f0747bac5677dc5.png)