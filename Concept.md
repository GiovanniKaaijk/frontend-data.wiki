## Concept

A user can see where the objects come from in a certain year. Via the timeline the user can select a specific area of which years he / she wants to display. The user can explore the map by zooming in on specific arias.
When a user clicks on a specific country, the user can see the colonial history of this country.

## Data

I will be using the following data:
- The location where objects have been found, maybe I will use latitude, longitude
- An external dataset containing the dates all the objects have been found
- An external dataset containing the colony history of the world

SPARQL query for the locations:
```
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX wgs84: <http://www.w3.org/2003/01/geo/wgs84_pos#>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX gn: <http://www.geonames.org/ontology#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?cho ?placeName ?date WHERE {
    ?cho skos:exactMatch/gn:parentCountry ?land .
    ?land gn:name ?placeName .
    OPTIONAL { ?cho dct:created ?date }
} 
LIMIT 10000
```
Result
```js
{
    cho: {type: "uri", value: "https://hdl.handle.net/20.500.11840/termmaster8241"}
    placeName: {type: "literal", value: "Nederland"}
}
```

## Sketch

### Non-clicked
![non-clicked](https://user-images.githubusercontent.com/43671292/68122882-b81ad480-ff0b-11e9-9ff1-2d8e399849ff.png)

### Clicked
The user is able to click on the timeline to select a specific area of years.

![clicked](https://user-images.githubusercontent.com/43671292/68122878-b7823e00-ff0b-11e9-9b0b-28b03b4a680c.png)

### Hover
When hovered over data, the user get's to see how many objects are coming from that area.

![hover](https://user-images.githubusercontent.com/43671292/68122879-b7823e00-ff0b-11e9-9223-32aa17265916.png)

## End result

<img width="1040" alt="Schermafbeelding 2019-11-14 om 14 16 18" src="https://user-images.githubusercontent.com/43671292/69723320-929f7600-1119-11ea-82f0-52a9fc8b3a92.png">
