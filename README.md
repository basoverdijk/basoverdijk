# BeerWood routes

`index.html` bevat de basiskaart. `beerwood-routes.html` is de interactieve Leaflet/CARTO-embed met route A, route B en vrij kiezen van twee locations.

## CARTO configureren

1. Vraag een CARTO Basemaps API-sleutel aan via [carto.com/basemaps/apikey](https://carto.com/basemaps/apikey/).
2. Zet de sleutel voordat de embed op de pagina wordt geladen:

   ```html
   <script>
     window.BEERWOOD_CARTO_API_KEY = 'JOUW_CARTO_SLEUTEL';
   </script>
   ```

   De embed voegt de sleutel als `?key=...` toe aan elke CARTO-tegel-URL. De sleutel is daarom zichtbaar in de paginacode; gebruik restricties waar CARTO die ondersteunt.

## Embedden op beerwood.nl

Plak de volledige inhoud van `beerwood-routes.html` in een Custom HTML-blok op de website. De embed gebruikt Leaflet, CARTO Voyager-kaartegels en de FOSSGIS-foot-routeringdienst voor wandeltroutes. De CARTO-sleutel is alleen voor de kaartegels; voor de wandeltroutes is geen sleutel nodig.

Voor productie is het verstandig een eigen wandeltrouteringsdienst af te spreken in plaats van de publieke FOSSGIS-dienst.

## Routegegevens

- De coördinaten zijn opgehaald via de PDOK-locatieserver.
- De zes brouwerijafbeeldingen zijn als embedded data in `beerwood-routes.html` opgenomen; aparte hosting is niet nodig.
- Stan op Vogelenzang 47 is toegevoegd als Holevoort-stop in route B.
- Lankelaar 23 ontbreekt als exact adres in PDOK; de getoonde coördinaat is een benadering van postcode 5737 ES.
- PDOK registreert het adres van Twan als Schutsstraat 29a.
