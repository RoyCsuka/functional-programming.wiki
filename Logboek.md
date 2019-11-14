# Week 1
## Maandag
Vandaag introductie gekregen van de opdracht voor Functional Programming in D3. Hiervoor heb ik vandaag een concept bedacht en geschetst die hieronder te zien is. 

Naast de schets heb ik ook nog een klein beetje gebrainstormd met woorden wat hieronder te zien is:
- Uitlijning van items op elkaar tonen op volgorde per jaar
- Top 10 categorieën met het grootste object per categorie per jaartal
- Wat kun je filteren op basis van tijd?
    - Aantal items per land a.d.h.v. een bepaalde tijdsperiode
        - Tropen museum heeft zoveel items gevonden en gedocumenteerd uit deze landen van een bepaalde tijdsperiod
        - Filter optie per 100 jaar

Ook heb ik mij vandaag nog bezig gehouden met het leren van [ES6 op deze website](https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/basic-javascript/).

## Dinsdag
Vandaag heb ik mijn concept gepresenteerd met een goedkeuring en ben ik verder gegaan met [ES6 op deze website](https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/basic-javascript/constructing-strings-with-variables). Als reminder voor mezelf en als begrip op wat ik gedaan heb, heb ik een apart [wiki page](https://github.com/RoyCsuka/functional-programming/wiki/Basic-JS) aangemaakt met notities voor bruikbare code.

Verder heb ik mij bezig gehouden met het opruimen van de data die ik uit SPARQL heb gehaald. Hoe ik de data eruit heb gehaald is hieronder te zien:
```
SELECT ?herkomst ?date ?extent WHERE {
    ?cho dc:title ?title .

    ?cho dct:created ?date .

    FILTER (CONTAINS (?herkomst, "Azië") OR
      CONTAINS (?herkomst, "Geografische herkomst") OR
      CONTAINS (?herkomst, "Amerika")
    )

  	FILTER (CONTAINS (?date, "eeuw"))
   	FILTER langMatches(lang(?title), "ned") # alleen Nederlandstalige cho's

    ?cho dct:spatial ?place . # haalt de locatie op van een object
    ?place skos:broader ?stad . # broader doet een stap omhoog
    ?stad skos:broader ?regio .
    ?regio skos:broader ?provincie .
    ?provincie skos:broader ?land .
    ?land skos:broader ?placeName .
    ?placeName skos:prefLabel ?herkomst .
}
```
Met de code hierboven haal ik de **"spatial" (land)** data op door omhoog te klimmen in de thesaurus en jaar elk object komt.

Het jaartal heeft veel data patronen en de tekst eeuw is een van de vele datapatronen die voorkomt in meerdere vormen. Hiervoor ga ik de data eerst opschonen.

## Woensdag
Vandaag heb ik mijn project opgezet met de roll-up.js tool, mijn SPARQL query data helemaal gefilterd en heb ik een begin gemaakt met het opschonen van data. Zo ben ik opzoek gegaan naar patronen in de data en ben ik gewoon begonnen met simpele stukjes code in een ```map()``` loop.
- Met dit stukje code heb ik alle vraagtekens weggehaald: ```item.date.value = item.date.value.replace(/[-?]/g, '');``` haal ik alle vraagtekens weg.
- Met dit stukje code heb ik alle haakjes weggehaald: ```item.date.value = item.date.value.replace(/[()]/g, '');```
- Met dit stukje code heb ik gezorgd dat alle tekst "ca" wordt vervangen door niks. ```if (item.date.value.includes("ca")) {
            item.date.value = item.date.value.replace(/ca/g, "");
        }```

## Donderdag
Vandaag heb ik de hele dag tegen een probleem aangelopen die ik zelf niet zag. Ik heb gister namelijk alle vraagtekens weggehaald met dit stukje code: ```item.date.value = item.date.value.replace(/[-?]/g, '');``` maar wat dit stukje code ook heeft gedaan is de streepjes weghalen tussen alle datums. Hierdoor ben ik een probleem gaan oplossen die er in eigenlijk niet hoort te zijn. Hieronder staat de code die ik heb gebruikt om de data te filteren op bijvoorbeeld deze waarde: 01012019 / 02022019.
```
if (item.date.value.length === 19 && item.date.value.includes(" / ")) {
            // Split alle items op een backslash
            let splitTwoNumbers = item.date.value.split(" / ")
        
            console.log(splitTwoNumbers)
        
            // console.log(splitTwoNumbers[0], splitTwoNumbers[1]);
        
            splitTwoNumbers.forEach(function(entry) {
                item.date.value = {
    				tussen: splitTwoNumbers[0].replace(/^.{4}/g, ''),
    				en: splitTwoNumbers[1].replace(/^.{4}/g, '')
    			}
                // console.log("entry" + entry);
            });
        
        }
```

Uit eindelijk heb ik de streepjes weer terug gezet en ben ik gaan filteren op alle jaartallen met 1 streepje.

## Vrijdag
Vandaag ben ik ver gekomen met het opschonen van data. Zo heb ik het voorbeeld van Robert na geschreven en mijn eigen soort data cleaning bedacht.
```
function main() {
    convertTimeToItem(jsonResultsDate);
    cleanDataYear(jsonResultsYear);
}
```
Deze main functie hierboven is de functie die al mijn data schoonmaakt. Zo heb ik in een map loop die de functie "cleanDataYear()" aanroept aangemaakt en de volgende de code heb geschreven om alle tekens eruit te halen
```
item.date.value = item.date.value.toUpperCase();
// Haalt alle haakjes "()" eruit
item.date.value = item.date.value.replace(/[()]/g, '');
// Haalt het ene resultaat weg met de waarde "[*1]"
item.date.value = item.date.value.replace(/[*1]/g, '');
// Haalt alle vraagtekens weg "?"
item.date.value = item.date.value.replace(/[?]/g, '');
// Haalt alle punten eruit "."
item.date.value = item.date.value.replace(/\./g,'');
```
Vervolgens heb ik allerlei patronen gezocht in tekst en deze met if statements vervang voor een lege string.
```
        if (item.date.value.includes("WOORDVANHETPATROON ")) {
            item.date.value = item.date.value.replace("WOORDVANHETPATROON", "");
        }
```
Wat hier het nadeel van was, is dat ik alle if statements moest herhalen met de woorden die erin voor kwamen.

# Week 2
## Maandag
Vandaag heb ik kennis gemaakt met SVG (wat je [hier](https://github.com/RoyCsuka/functional-programming/wiki/SVG) kunt lezen) en zo een begin gemaakt in D3. Hieronder een aantal aantekeningen van D3
- De D3 SVG begint altijd links boven in je scherm dus de X as loopt van links boven naar rechts boven en de Y as van linksboven naar linksonder.
- .enter() functie om cirkels aan te maken op basis van de .data()
- .selectAll(‘circle’) selecteert alle cirkels en hieronder definieer je of de circle in dit geval al bestaat en zo niet maak je de tag aan met .append(‘circle’).

Einde van je functie zet je 
.exit()
  .remove()

d3js.org
documentatie op GitHub
beta.vizhub.com

## Dinsdag
Vandaag heb ik wat over de scope van functies geleerd. Als ik binnen een loop een functie wil aanroepen buiten die scope is dat onmogelijk omdat mijn map genest zit in een andere functie. Hiervoor ben ik de hele dag bezig geweest om een andere manier te vinden. Ook ben ik uiteindelijk maar verder gegaan.

## Woensdag
### D3 uitleg van Danny. Hieronder wat aantekeningen:**
**Design**
- Wat zijn misleading graphs?
    - On-Ethische beïnvloede statistieke
    - Material design by google een check up op je data-vis > material.io/design/communication/data-visualization 
- Check slides voor verschillende aanpak voor kaart data-vis
**Patterns**
- Zet width en height van je SVG als var boven aan je file in D3
- Door de width en height niet te definieren krijg je een schaal bare breedte en hoogte
- Gebruik gewoon CSS voor styling
    - .attr(“class”, “naamClass”)
    - svg heeft fill of stroke nodig
- D3 inladen
    - Via script tag inladen
    - Met import {scaleLinear} from “d3-scale”  import {     scaleLinear,     format,     axisLeft } from “d3”;
- Data inside chain
    - .data(dataset) zit in een functie
- margin convention
    - margins buiten je svg kader
    - google dit
- .nice()
    - Die zet de begin en eind waarde erbij
- .scale()
    - scale linear is default
**Formatting**
- time format
    - .date() heeft meer mogelijkheden in D3 dan in JS
- Tick format
    - Een getal transfomeren van bijv 2.000.000 naar 2M.
- Geo JSON
    - geen lat en long maar coordinaten
- Geo projection

### 