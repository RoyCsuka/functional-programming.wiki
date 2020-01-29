# De feedback (van Laurens)
- Maak je code leesbaar
- Zorg dat er een visualisatie staat met D3
- Documenteer de code in je Wiki i.p.v. je logboek

# Leesbaarheid van mijn code
Het probleem van mijn code was vooral de namen van parameters & functies, de volgorde van alle functies en wat alles precies doet.

## Modules
Nu heb ik mijn code opgesplitst in modules. Dit is handiger want nu stop ik niet alles in 1 js file en kun je onderscheid maken tussen verschillende hoofd doeleindes. Bijvoorbeeld het schoonmaken van data heeft een hoofd doeleinde maar staat los van de kaart tekenen met SVG in D3.

## Leesbare functie en parameter namen
Zo heb ik iets beter nagedacht over de benaming van al mijn functies en heb ik bijvoorbeeld niet alle parameter namen hetzelfde genoemd. De volgorde is ook aangepast op basis van welke functie de volgende functie aanroept.

# D3 visualisatie
Zie de [livelink](https://roycsuka.github.io/functional-programming/public/) voor de ingeladen SVG map met D3. Voor de beoordeling kreeg ik het niet voor elkaar om het in D3 te verwerken.

## Wat stond er hiervoor?
Een console.log met de voorbereide data die doorgegeven moest worden aan de D3 functie om de kaart te tekenen. Eigenlijk was alleen cleanData.js alleen nog maar af.

# Documentatie van mijn code
De documentatie was geschreven in mijn logboek maar dit had op een aparte pagina moeten gebeuren in mijn Wiki aangezien er anders te veel ruis is.

## Impoteer alle modules en externe JS files in App.js
Hieronder zijn de algemene imports te zien die ik nodig heb voor dit project. Elke regel importeert iets anders namelijk, regel:
1. De D3 map plugin (zie [hier](https://github.com/d3/d3-geo-projection#geoNaturalEarth1) waarom deze import nodig is)
2. Importeer deze plugin om de GeoJSON te "encode'en" naar topology.
3. Importeer een extern JavaScript bestand "cleanData.js" die de data schoonmaakt en gereed voor D3
4. Importeer de map teken functie

<details><summary>De importeer code</summary>

```javascript
import { select , geoNaturalEarth1 } from 'd3'
import { feature } from 'topojson'
import { cleanedArr } from './cleanData.js';
import { drawMap } from './drawMap.js';
```

</details>

## Algemene variabele
### Laad de endpoint en mijn query in

<details><summary>Zie de code hiervoor</summary>

```javascript
const query = `PREFIX wgs84: <http://www.w3.org/2003/01/geo/wgs84_pos#>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX gn: <http://www.geonames.org/ontology#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

SELECT ?landLabel ?countryLat ?countryLong ?continentLabel ?contLat ?contLong ?date (COUNT(?cho) AS ?choCount) WHERE {
   ?cho dct:created ?date;
        dct:spatial ?plaats .

  FILTER (!REGEX(?date, "[NI]")) .

   ?plaats skos:exactMatch/gn:parentCountry ?land .
   ?land wgs84:lat ?countryLat .
   ?land wgs84:long ?countryLong .
   ?land gn:name ?landLabel .

  <https://hdl.handle.net/20.500.11840/termmaster2> skos:narrower ?continent .
  ?continent skos:prefLabel ?continentLabel .
  ?continent skos:narrower* ?place .
  ?cho dct:spatial ?place .


} GROUP BY ?date ?landLabel ?countryLat ?countryLong ?continentLabel ?contLat ?contLong
ORDER BY DESC(?choCount)`

// Mijn end-point
const endpoint = "https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-14/sparql"
```

</details>

### De standaard waardes die continu aangeroepen worden
1. De eerste "const" is het selecteren van een svg. Deze const zorgt ervoor dat er een SVG wordt aangemaakt als er nog geen 1 bestaat in de HTML en anders wordt die aangemaakt door D3 (dit is een van de mooie features van D3).
2. De tweede "const" mapSettings gaat over de settings van de kaart. Er staat een vertraging op het tonen van de cirkels op de kaart en de kaart is een klein stukje naar link met -11 op de X-as verplaatst en de Y-as is hetzelfde gebleven.
3. ```let data``` is aangemaakt omdat deze wordt gebruikt in de promise functie. Deze let wordt vervangen door cleanData.js maar daar kom ik later mee.
4. ```centuryVar = 2000;``` gaat vooral om een standaard begin waarde mee te geven zodat deze geselecteerd is.
5. Uiteindelijk wordt de hoofd functie aangeroepen die de visualisatie maakt:

```javascript
makeVisualization()
```

<details><summary>Bekijk de algemene variabele</summary>

```javascript
const svg = select('svg')
const mapSettings = {
    projection: geoNaturalEarth1().rotate([-11,0]),
    circleDelay: 11
}
// Global data variable
let data
// standaard waarde
let centuryVar = 2000;
```

</details>

## Main functie promise
In mijn hoofdfunctie roep ik twee externe functies aan van uit de import. De eerste is het tekenen van de map en de tweede gaat over het schoonmaken van de data. De promise ligt hem in het schoonmaken van de data omdat deze moet wachten op de response van de database.

<details><summary>De main functie</summary>

```javascript
// Our main function which runs other function to make a visualization
async function makeVisualization(){
    //Draw the map using a module
    drawMap(svg, mapSettings.projection)
    //Use the cleanedArr module to get and process our data
    data = await cleanedArr(endpoint, query)
    selectionChanged(data)
}
```

### Uitleg
1. De eerste functie in de async functie geeft twee parameters mee in de externe module "drawMap.js". De parameters gaan over de SVG selecteren en de settings van de map (beide [eerder uitgelegd](#de-standaard-waardes-die-continu-aangeroepen-worden))
2. In de tweede functie wordt de endpoint en de query meegegeven als parameters om de dataset op te halen en deels te kunnen filteren.
3. de ```selectionChanged(data)``` functie zit in de App.js. [Bekijk deze functie](#appjs)

</details>

## drawMap.js
Als eerst wordt de kaart getekend met twee plugins, 1 van D3 en 1tje van een github pagina om de continenten te tekenen i.p.v. landen.

<details><summary>De continenten JSON file</summary>
![json continenten](https://i.gyazo.com/0ce103b5f90eb398543825d073f9c36c.png)
</details>

<details><summary>De export functie code met 2 functies</summary>

```javascript
export function drawMap(container, projection){
    const pathGenerator = geoPath().projection(projection)
    setupMap(container, pathGenerator)
    drawContinents(container, pathGenerator)
}
```
</details>

**Functie 1**
<details><summary>Het opzetten van de kaart</summary>

```javascript
function setupMap(container, pathGenerator){
  container
    .append('path')
    .attr('class', 'sphere')
    .attr('d', pathGenerator({ type: 'Sphere' }))
}
```
</details>

**Functie 2**
<details><summary>Het instellen van de kaart</summary>

```javascript
function drawContinents(container, pathGenerator) {
  d3.json('https://piwodlaiwo.github.io/topojson//world-continents.json').then(data => {
    const countries = feature(data, data.objects.continent);
    container
      .append('g')
          .selectAll('path')
          .data(countries.features)
          .enter()
          .append('path')
          .attr("class", function(data,i) {
            data.properties.continent = data.properties.continent.toLowerCase().replace(/\s/g, '-');
            return data.properties.continent;
          })
          .attr('d', pathGenerator)
  })
}
```
</details>

## cleanData.js
Dit JavaScript bestand heb opnieuw omschreven op een andere pagina in [mijn Wiki](https://github.com/RoyCsuka/functional-programming/wiki/cleanData.js) aangezien dit een complexe uitleg nodig heeft.

## App.js
### selectionChanged() functie
Als de selectie is veranderd wordt deze functie uitgevoerd. De selectie gaat over de huidige geselecteerde eeuw.

> Hieronder filter ik naar de standaard waarde (die algemeen is verklaard in het begin "centruyVar") van de huidige eeuw waar wij in leven.

```javascript
let arrOfSelectedData = data.find(element => element.key == centuryVar);
```

> Hieronder verander ik de tekst met de huidige eeuw + 100 om de volgende tekst te kunnen tonen:

![huidige eeuw in tekst](https://i.gyazo.com/0c5cdbdc4bf08d072e6fd1003ff04b81.png)

<details><summary>Tel het totaal objecten van de huidige eeuw</summary>

```javascript
// Map door alle waardes heen en geef de waardes terug d.m.v. map()
let amountOfCountryValues = arrOfSelectedData.values.map(e => e.value).map(v => v.amountOfCountryItems);
// Tel alle waardes bij elkaar op
let amountOfAllItems = d3.sum(amountOfCountryValues)
// Vervang de eerste <b> binnen de <p> met alle opgetelde waardes
document.querySelector('p b:first-of-type').innerHTML =  amountOfAllItems;
```

</details>

<details><summary>Vervang het laatste cijfer met de huidige eeuw + (huidige eeuw + 100)</summary>

```javascript
document.querySelector("p b:last-of-type").innerHTML =  centuryVar + " & " + (centuryVar + 100);
```

</details>

### Minimale en maximale waardes
> Credits: https://stackoverflow.com/questions/11488194/how-to-use-d3-min-and-d3-max-within-a-d3-json-command/24744689

<details><summary>Credits code</summary>

```javascript
var max = d3.entries(data)
    // sort by value descending
    .sort(function(a, b) { return d3.descending(a.value, b.value); })
    // take the first option
    [0];
```

</details>

> Om de minimale waarde te berekenen heb ik de sortering omgedraaid (van descending naar ascending)

<details><summary>Naar mijn eigen gemaakte code</summary>

```javascript
// Check min en max van huidige selectie
// create an array of key, value objects
let max = d3.entries(amountOfCountryValues)
    .sort(function(a, b) {
        return d3.descending(a.value, b.value);
    })[0].value;
let min = d3.entries(amountOfCountryValues)
    .sort(function(a, b) {
        return d3.ascending(a.value, b.value);
    })[0].value;
```

</details>

## plotLocations()
Om de locaties te plotten op de getekende kaart heb ik de volgende parameters meegegeven:
1. svg
2. flattened
3. mapSettings.projection
4. min
5. max

### Gebruik van de schaal
Uit de parameter heb ik min & max gebruikt om de schaal te bepalen van de grootte van de cirkels. De schaal zal altijd de minimale waarde en de maximale waarde hebben als .domain en de .range stel ik in met pixels.

<details><summary>Bekijk de code voor de schaal</summary>

```javascript
const scale = d3.scaleLinear().domain([ min, max ]).range([ 15, 90 ]);
```

</details>

### De cirkels en teksten

<details><summary>Algemene variabele van de cirkels en teksten</summary>

```javascript
let circles = svg.selectAll('circle').data([data][0])
let text = svg.selectAll('text').data([data][0])
```

</details>

> De enter, update en exit doet nu nog niks omdat de data niet nog een keer door deze functie nu nog maar 1x wordt uitgevoerd. Dit is wel alvast een voorbereiding op het vervolg van dit project.

<details><summary>Enter, update en exit code</summary>

```javascript
// update
circles
    .attr('cx', d => projection([d.contLong, d.contLat])[0])
    .attr('cy', d => projection([d.contLong, d.contLat])[1])
    .attr('r', function(d) { return scale(d.amountOfCountryItems) })

text
    .attr('x', d => projection([d.contLong, d.contLat])[0])
    .attr('y', d => projection([d.contLong, d.contLat])[1])
        .text(d => d.amountOfCountryItems)

// enter
circles
    .enter()
    .append('circle')
        .attr('cx', d => projection([d.contLong, d.contLat])[0])
        .attr('cy', d => projection([d.contLong, d.contLat])[1])
        .attr('r', function(d) { return scale(d.amountOfCountryItems) })
        .attr('opacity', 0.8)
text
    .enter()
    .append('text')
        .attr('x', d => projection([d.contLong, d.contLat])[0])
        .attr('y', d => projection([d.contLong, d.contLat])[1])
            .text(d => d.amountOfCountryItems)

// exit
circles
    .exit()
    .remove()
text
    .exit()
    .remove()
```

[zie mijn Wiki pagina voor meer uitleg hierover](https://github.com/RoyCsuka/functional-programming/wiki/Enter,-update-en-exit)
</details>