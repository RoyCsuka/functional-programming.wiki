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

Het jaartal heeft veel data patronen en de tekst eeuw is een van de vele datapatronen die voorkomt in meerdere vormen. Hiervoor ga ik de data eerst opschonen. De data heb ik geëxporteerd als JSON bestand en ben ik de volgende punten stap voor stap af gegaan (de waarde "X" staat voor een getal):

**Met de resultaten ```X-01-01``` uit de datum**
- [ ] Vervang ik "-01-01" voor een lege array met .replace

## Woensdag
Vandaag heb ik mijn project opgezet met de roll-up.js tool, mijn SPARQL query data helemaal gefilterd en heb ik een begin gemaakt met het opschonen van data. Zo ben ik opzoek gegaan naar patronen in de data en ben ik gewoon begonnen met simpele stukjes code in een ```map()``` loop.
- Met dit stukje code heb ik alle vraagtekens weggehaald: ```item.date.value = item.date.value.replace(/[-?]/g, '');``` haal ik alle vraagtekens weg.
- Met dit stukje code heb ik alle haakjes weggehaald: ```item.date.value = item.date.value.replace(/[()]/g, '');```
- Met dit stukje code heb ik gezorgd dat alle tekst "ca" wordt vervangen door niks. ```if (item.date.value.includes("ca")) {
            item.date.value = item.date.value.replace(/ca/g, "");
        }```

## Donderdag
Vandaag heb ik de hele dag tegen een probleem aangelopen die ik zelf niet zag. Ik heb gister namelijk alle vraagtekens weggehaald met dit stukje code: ```item.date.value = item.date.value.replace(/[-?]/g, '');``` maar wat dit stukje code ook heeft gedaan is de streepjes weghalen tussen alle datums. Hierdoor ben ik een probleem gaan oplossen die er in eerste instantie niet was. Hieronder staat de code die ik heb gebruikt om de data te filteren op bijvoorbeeld deze waarde: 01012019 / 02022019.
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