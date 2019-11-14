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
Vandaag heb ik wat over de scope van functies geleerd. Als ik binnen een loop een functie wil aanroepen buiten die scope is dat onmogelijk omdat mijn map genest zit in een andere functie. Nu ik weet wat een scope is binnen JavaScript heb ik een idee hoe ik mijn code functioneler kan maken.

Eerst heb ik een functie schrijven die tekens weghaalt en daarna deze functie herhaalt binnen een .map() per item in de array. Hieronder staat het proces van de schoonmaak functie
**Eerst heb ik alles lowerCase gemaakt en check ik binnen mijn functie of de waarde in de array een string is**
```
// Alles naar lowercase ivm verschillen in strings "ca" en  "Ca"
theData.value = theData.value.toLowerCase();

// voor de zekerheid checken of de waarde een string is (zekeren voor het onzekeren)
if(theData.value && typeof theData.value === "string") {}
```
Hierna heb ik voor alle rare tekens weer de "if" statements gebruikt. Alleen dit werd omslagtig werk waardoor ik nu een forEach heb geschreven door Wiebe zijn code te bekijken. In de eerste regel geef ik aan welke tekens vervangen moeten worden voor een lege string en daarna geef ik met forEach aan dat "theData" (parameter van de cleanDataYear functie en de waarde van een object) vervangen moet worden door de aangemaakt array.  Via [deze site](https://www.regextester.com/) wist ik welke regix ik nodig had om iets te vervangen
```
        // array van de tekens die ik als eerst wil vervangen
        var replaceSymbolsArr = [/\(/, /\)/, , /\?/, /\./, /\,/, /\s/, /\'/, /\:/, /\;/]
        // regix tekens vervangen met niks met for loop
        replaceSymbolsArr.forEach(value =>
            theData.value = theData.value
            .replace(
                new RegExp(value, "g"), ""
            )
        )
```
Hierna console.log(theData.value) en kwam ik erachter dat eeuw af en toe ook als eeeuw geschreven wordt omdat ik de spaties er tussenuit heb gehaald. Hierdoor heb ik het volgende stukje schreven
```
theData.value = theData.value.replace("eeeuw", "eeuw")
```
daaronder heb ik gezorgd dat alle karakters eruit werden gehaald door het complete alphabet te vervangen voor een lege string.
```
// Props: Wiebe die met het idee kwam dat je het hele alphabet kan vervangen waardoor er geen gekke karakters meer staan.
        var replaceCharacterssArr = ["a","b","c","d","e","f","g","h","i","j","k","l","f","g","h","i","j","k","l","m","n","o","p","q","r","s","t","u","v","w","x","y","z"]
        replaceCharacterssArr.forEach(el =>
            theData.value = theData.value
            .replace(
                new RegExp(el, "g"), ""
            )
        )

        if (theData.value.includes("/")) {
            theData.value = theData.value.replace('/', "-");
        }
```
_*Proces gaat verder op woensdag_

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

Wat vandaag nog meer aanbod kwam was het opschonen van data. Ik heb opgepakt waar ik gister gebleven was. Als ik nu console.log() op theData.value binnen mijn .map() functie krijg ik resultaten met twee getallen of meer. Dit heb ik opgelost door de onderstaande code en met hulp van [stackoverflow](https://stackoverflow.com/questions/25095789/return-an-object-key-only-if-value-is-true) & Wiebe:
```
        // Props: Wiebe kwam met het idee om alle waardes met "eeuw" een waarde true mee te geven als de string dit bevat. Hierdoor kun je een functie schrijven die er twee nullen achter zet als de waarde true is nadat alle karakters van het alphabet zijn verwijderd.
        if(theData.value.includes("eeuw")) {
            theData.eeuw = true
            theData.value = theData.value.replace("eeuw", "")
        } else {
            theData.eeuw = false
        }
```
Ook heb ik het zelfde gedaan voor "v.chr.", "n.chr.", "bc" en "ad". Deze waardes heb ik niet meer in een functie verwerkt wegens tijdsgebrek. Wel heb ik eeuw vervangen voor twee nullen. Alle waardes die eruit kwamen van de eeuw die ik moest vervangen voor twee getallen staan hieronder. Na alle gekke tekens eruit gehaald te hebben heb ik gekeken hoeveel karakters er per split waarde waren. Links laat de originele data zien en rechts de data die ik in de functie ga bewerken. Dit zijn de patronen die in eeuw voorkomen.
1ehelft20			120			
2ehelft19			219
ca14e-15			14-15		
9e-10ca				9-10	
eind19e-begin20			19-20
13-1905				13-1905
14origineel;1977afgietsel	141977
9origneel;1906			91906
1920				1920
Deze code is hieronder te lezen:
```
// Functie die de eeuwen split op een streepje
function splitStringEeuw(data) {
    var splitEeuw = data.toString().split("-")
    // Als de eerste waarde twee karakters heeft
    if(splitEeuw[0].length === 2) {
        return splitEeuw[0] + "00" // geeft de eerste waarde terug met twee nullen
    } else if(splitEeuw[0].length === 3) {
        // geeft voegt het tweede karakter met het derde karakter samen met twee nullen
        return splitEeuw[0][1] + splitEeuw[0][2] + "00"
    } else if(splitEeuw.length === 1) {
        // alle waardes die geen "-" bevatten die zijn goed
        return splitEeuw
    } else if(splitEeuw.length[0] >= 5) {
        // alle waardes die gelijk of langer zijn dan 5 karakters worden gesliced op de laatste vier waardes
        return splitEeuw.split(-4)
    } else {
        // Geeft de eerste waarde terug van 19-20 of 9-10 want mijn visualisatie laat alles zien tussen een bepaalde eeuw
    } elseif(splitEeuw[1].length <= 2) {
        return splitEeuw[1] + "00"
    } else {
         // Geef de eerste waarde gewoon terug
         return splitEeuw[0]
    }
}
```

Ook vind ik nog getallen met een "/" en die zet ik om naar een "-".
```
if (theData.value.includes("/")) {
    theData.value = theData.value.replace('/', "-");
}
```

Voor de rest ben ik gaan uitzoeken hoe ik het gemiddelde van twee getallen moest gaan uit rekenen. Hiervoor heb ik Wiebe zijn code gebruikt. Erg slim en herbruikbaar!
```
// Props: Wiebe
function splitStringCalcAverage(data) {
    var splitString = data.split("-")

    if (splitString.length === 2) {
        // bereken het gemiddelde met een andere functie van de waarde 1997-1998
        return averageTwoYearsValue(splitString[0], splitString[1])
    } else {
        // return van 01-01-1998 alleen de waarde 1998
        return splitString[2]
    }
}

// Props: Wiebe
function averageTwoYearsValue(firstValue, secondValue) {
    return Math.round((firstValue*1 + secondValue*1) / 2);
}
```
## Donderdag
Vandaag heb ik vooral aan mijn Wiki gezeten en nog een korte presentatie gehad voor de klant. Verder ben ik nog gaan stoeien met D3. Zo heb ik de twee voorbeelden gebruikt die Laurens voorstelde en heb ik tutorials gekeken van youtube om D3 beter te begrijpen. Zo heb ik mijn kaart neer kunnen zetten en wat in D3 kunnen maken. Ook heb ik deze [tutorial](http://learnjsdata.com/group_data.html) bekeken hoe het transformeren van data werkt.