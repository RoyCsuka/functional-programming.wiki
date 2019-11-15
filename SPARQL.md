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

## 4. Aantal objecten per land op basis van een tijdsperiode met sortering van groot naar klein.
Uiteindelijk heb ik nog een iteratie slag gemaakt samen met Ivo die zorgde voor de verbintenis van land en jaartallen. Dit is ook de query die ik gebruikt heb.
```
PREFIX wgs84: <http://www.w3.org/2003/01/geo/wgs84_pos#>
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

# let op: geeft aantal van unieke combinaties van ?date en ?landLabel
SELECT ?landLabel ?lat ?long ?date (COUNT(?cho) AS ?choCount) WHERE {
   ?cho dct:created ?date;
        dct:spatial ?plaats .
 # We willen geen datums die de string [NI] bevatten
   FILTER (!REGEX(?date, "[NI]")) . #zorgt ervoor dat de string "NI" niet wordt meegenomen
 # geef het label van het land waar de plaats ligt en de lat/long van het land
   ?plaats skos:exactMatch/gn:parentCountry ?land .
   ?land wgs84:lat ?lat .
   ?land wgs84:long ?long .
   ?land gn:name ?landLabel .
} GROUP BY ?date ?landLabel ?lat ?long
ORDER BY DESC(?choCount)
```
Het eind resultaat:
![Database resultaten](https://github.com/RoyCsuka/assets/blob/master/database-eindresultaat.png)