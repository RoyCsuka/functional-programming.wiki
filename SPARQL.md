In deze Wiki laat ik de stappen zien die ik genomen heb om het aantal objecten te tellen.

## 1. Eerste resultaten
Als eerst heb ik geprobeerd om alle landen met alle tijdsperiodes van deze objecten op te halen
```
SELECT ?landLabel ?date ?extent WHERE {
    FILTER (!REGEX(?date, "[NI]")) . #zorgt ervoor dat de string "NI" niet wordt meegenomen

    # Dit filtert drie specifieke landen eruit. Hiermee heb ik namelijk als eerst de data opgeschoond in JS.
    FILTER (CONTAINS (?landLabel, "South Africa") ||
        CONTAINS (?landLabel, "Mali") ||
        CONTAINS (?landLabel, "Mozambique")
    ) .

    ?cho dct:created ?date .

    ?svcn skos:exactMatch/gn:parentCountry ?land .
    ?land gn:name ?landLabel .
}
```

## 2. Aantal objecten per land
De code hieronder telt het aantal objecten per land die in de database te vinden zijn.
```
# Telt aantal objecten per land**
SELECT ?landLabel (COUNT(?cho) AS ?choCount) WHERE {
   ?cho dct:created ?date;
        dct:spatial ?plaats .
 # We willen geen datums die de string [NI] bevatten
   FILTER (!REGEX(?date, "[NI]")) . #zorgt ervoor dat de string "NI" uit de datum niet wordt meegenomen
 # geef het label van het land waar de plaats ligt
   ?plaats skos:exactMatch/gn:parentCountry ?land .
   ?land gn:name ?landLabel .
} GROUP BY ?landLabel
ORDER BY DESC(?choCount)
```

## 3. Aantal objecten per land op basis van een tijdsperiode
De code hieronder telt het aantal objecten per land op basis van een tijdsperiode die exact overeen komen.
```
# let op: geeft aantal van unieke combinaties van ?date en ?landLabel
SELECT ?date ?landLabel (COUNT(?cho) AS ?choCount) WHERE {
   ?cho dct:created ?date;
        dct:spatial ?plaats .
 # We willen geen datums die de string [NI] bevatten
   FILTER (!REGEX(?date, "[NI]")) . #zorgt ervoor dat de string "NI" uit de datum niet wordt meegenomen
 # geef het label van het land waar de plaats ligt
   ?plaats skos:exactMatch/gn:parentCountry ?land .
   ?land gn:name ?landLabel .
} GROUP BY ?date ?landLabel
ORDER BY DESC(?choCount)
```
Het resultaat:
![Database resultaten](https://github.com/RoyCsuka/assets/blob/master/database-resultaat.png)