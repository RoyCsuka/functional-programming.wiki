# freecodecamp.com
## += operator
zorgt ervoor dat de waarde zelf gevoegd wordt met een nieuwe waarde. Hierdoor hoef je niet de waarde te herhalen en een + toe te voegen.
```
var someAdjective = "geweldig!";
var myStr = "Dit blok is ";
myStr += someAdjective;
```
## .length
- Dit is een methode die het aantal karakters terug geeft van een string.
- Ook kan dit het aantal objecten tellen in een array het ligt er net aan hoe je hem toepast.
- Met .length[-1] krijg ik de laatste karakter terug van een string.

## array
- Dit is een geneste array: ```var myArray = [["eerste item", 1.1], ["andere item", 1.2]];``` (multi-dimensional arrray)
De geneste array spreek je weer op deze manier aan: myArray[0][1] dan krijg ik ["eerste item", 1.1] terug.

# Weghalen en toevoegen van data
## .push()
- Met deze functie zorg je ervoor dat je data aan het einde van je array toevoegt. Hieronder voeg je een geneste array element toe aan "mijnArray".
```
var mijnArray = [["Erik", 23], ["Gast", 2]];
mijnArray.push(["Roy jonguh!", 3])
```
**Resultaat:** de geneste array Roy jonguh!, 3 is toegevoegd

## .pop()
```
var mijnArray = [["Erik", 23], ["Gast", 2]];
var verwijderVanMijnArray = mijnArray.pop();
```
**Resultaat:** alleen de geneste array Gast, 2 is weggehaald

## .shift()
```
var mijnArray = [["Erik", 23], ["Gast", 2]];
var verwijderVanMijnArray = mijnArray.shift();
```
**Resultaat:** alleen de geneste array Erik, 23 is weggehaald

## .unshift()
```
var mijnArray = [["Erik", 23], ["Gast", 2]];
mijnArray.unshift(["nieuwe array", 1]);
```
**Resultaat:** de geneste array nieuwe array, 1 is toegevoegd