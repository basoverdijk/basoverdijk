# BeerWood routes

`index.html` bevat de basiskaart. `beerwood-routes.html` is de interactieve embed met route A, route B en vrij kiezen van twee locations.

## Embedden op beerwood.nl

Plak de volledige inhoud van `beerwood-routes.html` in een Custom HTML-blok op de website. De embed gebruikt Leaflet, CARTO/OpenStreetMap-kaartegels en de FOSSGIS-foot-routeringdienst; er is geen API-sleutel nodig.

## Routegegevens

- De coördinaten zijn opgehaald via de PDOK-locatieserver.
- Holevoort heeft nog geen adres. Route B is daarom een concept en berekent de verbinding tussen Twan en De Molen zonder Holevoort.
- Lankelaar 23 ontbreekt als exact adres in PDOK; de getoonde coördinaat is een benadering van postcode 5737 ES.
- PDOK registreert het adres van Twan als Schutsstraat 29a.

Voor productie is het verstandig een eigen wandeltrouteringsdienst af te spreken in plaats van de publieke FOSSGIS-dienst.
