# freecodecamp.com
## += operator
zorgt ervoor dat de waarde zelf gevoegd wordt met een nieuwe waarde. Hierdoor hoef je niet de waarde te herhalen en een + toe te voegen.
```
var someAdjective = "geweldig!";
var myStr = "Learning to code is ";
myStr += someAdjective;
```
## .length
- Dit is een methode die het aantal karakters terug geeft van een string.
- Ook kan dit het aantal objecten tellen in een array het ligt er net aan hoe je hem toepast.
- Met .length[-1] krijg ik de laatste karakter terug van een string.

## array
- Dit is een geneste array: ```var myArray = [["eerste item", 1.1], ["andere item", 1.2]];``` (multi-dimensional arrray)

# Weghalen en toevoegen van data
## .push()
- Met deze functie zorg je ervoor dat je data aan het einde van je array toevoegt. Hieronder voeg je een geneste array element toe aan "myArray".
```
var myArray = [["John", 23], ["cat", 2]];
myArray.push(["dog", 3])
```
**Resultaat:** de geneste array dog, 3 is toegevoegd

## .pop()
```
var myArray = [["John", 23], ["cat", 2]];
var removedFromMyArray = myArray.pop();
```
**Resultaat:** alleen de geneste array cat, 2 is weggehaald

## .shift()
```
var myArray = [["John", 23], ["cat", 2]];
var removedFromMyArray = myArray.shift();
```
**Resultaat:** alleen de geneste array John, 23 is weggehaald

## .unshift()
```
var myArray = [["John", 23], ["cat", 2]];
myArray.unshift(["nieuwe array", 1]);
```
**Resultaat:** de geneste array nieuwe array, 1 is toegevoegd