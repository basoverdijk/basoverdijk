# BeerWood routes

`index.html` bevat de basiskaart. `beerwood-routes.html` is de interactieve Google Maps-embed met route A, route B en vrij kiezen van twee locations.

## Google Maps configureren

1. Maak een Google Cloud-project en koppel facturering.
2. Schakel de **Maps JavaScript API** en **Routes API** in.
3. Maak een browsersleutel met HTTP-referer-restricties voor `https://www.beerwood.nl/*` en `https://beerwood.nl/*`.
4. Zet de browsersleutel voordat de embed op de pagina wordt geladen:

   ```html
   <script>
     window.BEERWOOD_GOOGLE_MAPS_API_KEY = 'JOUW_BROWSER_SLEUTEL';
   </script>
   ```

   Een browsersleutel is zichtbaar in de paginacode. De referer-restricties zijn daarom essentieel.

## Embedden op beerwood.nl

Plak de volledige inhoud van `beerwood-routes.html` in een Custom HTML-blok op de website. De embed laadt Google Maps JavaScript API dynamisch en gebruikt de Routes-library voor wandeltroutes.

## Routegegevens

- De coördinaten zijn opgehaald via de PDOK-locatieserver.
- Holevoort heeft nog geen adres. Route B is daarom een concept en berekent de verbinding tussen Twan en De Molen zonder Holevoort.
- Lankelaar 23 ontbreekt als exact adres in PDOK; de getoonde coördinaat is een benadering van postcode 5737 ES.
- PDOK registreert het adres van Twan als Schutsstraat 29a.
