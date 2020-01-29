# Eerste stappen
## Export functie
Binnen deze functie wordt continu de data vervangen voor een nieuwe functie.
1. De data wordt opgehaald met de ```loadData(url, query)``` functie.
2. Er wordt gefilterd op het continentLabel in de dataset.
3. de ```cleanData()``` functie wordt aangeroepen die de complete dataset recht trekt en schoonmaakt.

<details><summary>Bekijk de export functie</summary>

```javascript
// export functie zorgt voor database resultaten
export async function cleanedArr(endpoint, query){
    //Load the data and return a promise which resolves with said data
    let data = await loadData(endpoint, query)
    data = data.filter(entry => filterData(entry, "continentLabel"))
    // Cleaning of year, number of items and continent
    data = cleanAllData()
    // console.log("cleaned data of items: ", data)
    data = data.map(cleanData)
    // console.log("cleanedData: ", data)
    data = calculateAndGroup(data)
    // console.log("End of cleanData", data)
    return data
}
```

</details>

## Alles naar lowerCase
In de console.log van de data kwam ik verschillende tekens teken die soms wel en soms niet een hoofdletter hadden en omdat het filteren en schoonmaken hoofdletter gevoelig is heb ik alles naar kleine letters gebracht met het stukje code hieronder.

```javascript
// Alles naar lowercase ivm verschillen uit de data zoals: "ca" en  "Ca"
theData.value = theData.value.toLowerCase();
```

## Tekens vervangen
**Symbolen**
Hieronder is te zien hoe ik alle symbolen weghaal die ik gevonden heb in de database. Met een forEach loop vervang ik alle symbolen in de jaartallen voor een lege waarde.

<details><summary>Bekijk de loop</summary>

```javascript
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

</details>

**Teksten vervangen**
In de jaartallen stonden ook karakters zoals: "eeuw", "bc", "vchr" enzovoort. Deze data haal ik met de onderstaande code weg.

<details><summary>Bekijk de code</summary>

```javascript
theData.value = theData.value.replace("eeeuw", "eeuw")

// Props: Wiebe en Stackoverflow (zie hieronder)
// https://stackoverflow.com/questions/25095789/return-an-object-key-only-if-value-is-true
// Stackoverflow heeft mij duidelijk gemaakt dat je een nieuwe key aan je object kan meegeven die de waarde true kan hebben.
if(theData.value.includes("bc")) {
    theData.bc = true
    theData.value = theData.value.replace("bc", "");
    if (theData.value.includes("ad")) {
        theData.adValue = true
        theData.value = theData.value.replace("ad", "");
    } else {
        theData.adValue = false
    }
} else {
    theData.bc = false
}

if(theData.value.includes("vchr")) {
    theData.vchr = true
    theData.vchr = theData.value.replace("vchr", "")
} else {
    theData.vchr = false
}

if(theData.value.includes("eeuw")) {
    theData.eeuw = true
    theData.value = theData.value.replace("eeuw", "")
} else {
    theData.eeuw = false
}

// verwijder het complete alfabet
var replaceCharacterssArr = ["a","b","c","d","e","f","g","h","i","j","k","l","f","g","h","i","j","k","l","m","n","o","p","q","r","s","t","u","v","w","x","y","z"]
replaceCharacterssArr.forEach(el =>
    theData.value = theData.value
    .replace(
        new RegExp(el, "g"), ""
    )
)

// Als de waarde een slash bevast vervang deze voor een streepje zodat ik hier later wat mee kan doen
if (theData.value.includes("/")) {
    theData.value = theData.value.replace('/', "-");
}

```

</details>

## Het gemiddelde berekenen van twee jaartallen
Nadat alle alle waardes deels schoon zijn gemaakt check ik of de waardes een min teken bevatten om het gemiddelde te berekenen.

<details><summary>Functie die het gemiddelde berekenen aanroept</summary>

```javascript
// Roept splitStringCalcAverage functie aan als de data 1999-2000 is bijv.
if(callCleanAll.value.includes("-") && callCleanAll.value.length >= 9) {
    callCleanAll.value = splitStringCalcAverage(callCleanAll.value)
}
```

</details>

<details><summary>Het gemiddelde berekenen met de gesplitte waarde</summary>

```javascript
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
```
</details>

Het gemiddelde berekenen uit de if statement (zie vorige code blok)

<details><summary>Bekijk berekening</summary>

```javascript
function averageTwoYearsValue(firstValue, secondValue) {
    return Math.round((firstValue*1 + secondValue*1) / 2);
}
```
</details>

## Maak van eeuw een getal
Nadat ik de waardes eeuw: true; mee heb gegeven in de dataset check ik of dit bestaat en vervang ik het minteken met twee nullen, of ik snij alle waardes met 4 getallen af vanaf achteraan of het is al een correcte waarde.

<details><summary>Zie code</summary>

```javascript
if(callCleanAll.eeuw === true && callCleanAll.vchr === false) {
    if(callCleanAll.value.length === 1) {
        callCleanAll.value.replace("-", "")
        callCleanAll.value + "00";
    } else if(callCleanAll.value.length >= 5 && !callCleanAll.value.includes("-")) {
        callCleanAll.value.slice(-4)
    } else {
        callCleanAll.value = splitStringEeuw(callCleanAll.value)
    }
}
```
</details>

## deleteUnformattedData()
Omdat er te weinig tijd was om de complete dataset schoon te maken heb ik het opgelost met de onderstaande functie die wordt aangeroepen net voor de return. Uiteindelijk plak ik achter alle waardes twee nullen.

<details><summary>Zie de functie</summary>

```javascript
function deleteUnformattedData(array) {
    const finalArray = array.filter(item => {
        if (item.date.value.toString().length === 4 && item.date.value <= 2019 && item.date.value >= 0) {
            return item
        }
    })
 return finalArray
}

// Maakt van alle waardes een eeuw door de eerste twee cijfers te selecteren en er twee nullen achter te plakken.
callCleanAll.value = callCleanAll.value[0] + callCleanAll.value[1] + "00"
```
</details>

## .nest()
Nadat alle waardes terug gegeven zijn gebruik ik de D3 nest functie. Wat dit doet is de data groeperen op een object die jij selecteert en hiervan de key values te maken. Uiteindelijk gebruik ik ook nog de .sortKeys() functie om de volgorde van eeuwen aflopend te tonen en een dubbele nesting omdat ik de eeuwen en de continenten genest moet hebben (onder elke eeuw vallen continenten).

<details><summary>Bekijk .nest() functie</summary>

```javascript
function calculateAndGroup(source){
    let transformed =  d3.nest()
    .key(d => d.date).sortKeys(d3.descending)
        .key(d => d.continentLabel)
            .rollup(d => {
                return {
                    amountOfCountryItems: Number(d3.sum(d.map(itemsPerCountry => itemsPerCountry.choCount))),
                    contLat: d[0].contLat,
                    contLong: d[0].contLong,
                    country: d[0].landLabel,
                    countryLat: d[0].countryLat,
                    countryLong: d[0].countryLong,
                    continent: d[0].continentLabel,
                    date: d[0].date
                }
            })
        .entries(source);
    return transformed
}
```
</details>