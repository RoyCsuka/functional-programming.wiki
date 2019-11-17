# Eerste stappen
## Opzet van het project
Vandaag heb ik mijn project opgezet met de roll-up.js tool, mijn SPARQL query data helemaal gefilterd en heb ik een begin gemaakt met het opschonen van data. Ik ben eerst opzoek gegaan naar patronen in de data en vanuit daar met simpele stukjes code in een .map() loop de data gefilterd.
### Importeren van local JSON file
Om de data te bewerken roep ik eerst lokaal in mijn bestanden het JSON bestand aan om de data te bewerken. 
```
import config from './queryResults.json'
const jsonResults = config.results.bindings
```
### Gekke tekens weghalen
Met dit stukje code: ```item.date.value = item.date.value.replace(/[-?]/g, '');``` haal ik alle vraagtekens weg.
Met dit stukje code: ```item.date.value = item.date.value.replace(/[()]/g, '');```  heb ik alle haakjes weggehaald
Met dit stukje code: ```if (item.date.value.includes("ca")) { item.date.value = item.date.value.replace(/ca/g, ""); }``` worden alle "ca" teksten wordt vervangen door niks.

### Fout in mijn code
Donderdag heb ik de hele dag tegen een probleem aangelopen die ik zelf niet zag. Ik heb gister namelijk alle vraagtekens weggehaald met dit stukje code: ```item.date.value = item.date.value.replace(/[-?]/g, '');```. Dit stukje code zorgde ervoor dat alle streepjes ook weg werden gehaald. Hierdoor ben ik een probleem gaan oplossen die er in eigenlijk niet hoort te zijn. **De data die ik ben gaan filteren: 01012019 / 02022019**.

# Hoofd functie
Hieronder maak ik een main functie aan omdat ik meerdere functies wil uitvoeren om data te filteren.
```
// Dezen functie schoont alle data op
function cleanAllData() {
    // https://stackoverflow.com/questions/11385438/return-multiple-functions
    let cleanYear = convertToYear(jsonResults);
    let makeValueNumber = numberOfItemsPerYearAndCountry(jsonResults);
    return cleanYear && makeValueNumber
}
```
De "convertToYear" functie gaat over het schoonmaken van alle jaartallen
De "numberOfItemsPerYearAndCountry" functie zorgt ervoor dat alle items per jaar en per land naar een cijfer worden geconverteerd.

## Hoofd functie aanroepen en data schoonmaken
Met ```cleanAllData(data)``` voer ik de hoofd functie uit. Met de functie "convertToYear" voer ik als eerst uit om de jaartallen op te schonen.

# Jaartallen schoonmaken
Met de functie en loop hieronder loop ik over elk item.
```
function convertToYear(item) {
    item.forEach(el => {
       // code om alles schoon te maken.
    }
}
```
Alle code in deze forEach loop zijn alle subkopjes onder "Jaartallen schoonmaken".

## Filter op tekens en karakters
In de forEach loop roep de eerste functie aan ```var callCleanAll = cleanAllCharactersOfYear(el.date)``` om alle gekke karakters en tekens weg te halen. Die functie staat hieronder
```
// functie die alle gekke tekens en karakters schoonmaakt
function cleanAllCharactersOfYear(theData) {
   // Code in deze functie staat hieronder
   return theData
}
```

### Alles naar lowerCase
In de console.log van (theData) kwam ik verschillende tekens teken die soms wel en soms niet een hoofdletter hadden en omdat het filteren hoofdletter gevoelig is heb ik alles naar kleine letters gebracht met het stukje code hieronder.
```
// Alles naar lowercase ivm verschillen in strings "ca" en  "Ca"
theData.value = theData.value.toLowerCase();
```
### Alle gekke tekens weghalen
Eerst had ik het zo gedaan per teken:
```
theData.value = theData.value.replace("eerste gekke teken", "")
theData.value = theData.value.replace("tweede gekke teken", "")
```
Uiteindelijk zo:
```
theData.value = theData.value.replace("eerste gekke teken", "")
                             .replace("tweede gekke teken", "")
```
En uiteindelijk met een forEach loop:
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