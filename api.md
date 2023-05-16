# API's

## Browser API’s
Wat is het

### Api 1
Hoe werkt het 

### Api 2
Hoe werkt het 

### Vergelijking
Verschillende uitleggen

### Gekozen API
Waarom ik deze heb gekozen

<br><br>
## Third party API's 
De naam zegt het al een beetje. De Third party API's halen data op van een externe database die door andere al zijn gemaakt en je leven een stuk makkelijker maken. Aangezien mijn concept gaat over concerten en ik in mijn feature een lijst met artiesten en band wil gebruiken ben ik opzoek gegaan naar een muziek API. Om dus zelf zo'n hele lijst te maken gaat mij veel werk kosten dus i9k ben opzoek gegaan. Al snel kwam ik de API van Spotify en Genius tegen. Maar nu is de vraag welke ga ik gebruiken en hoe zit het in elkaar?

### Spotify 
Door de API van Spotify kan je de meta data krijgen van de content, playlist aanpassen en maken, recommandaties krijgen en nummers afslepen. Hieruit kan ik dus een lijst halen van Artiesten ene bands vanwege de content meta data. Om deze date te krijgen moet je via je Spotify account een app maken en een access token aanvragen. Voor de Access token heb je een `client_id` en `client_secret` nodig van de app om het te kunnen laten werken. (zie diagram hieronder). <br><br>
<img width="40%" alt="auth-client-credentials" src="https://github.com/Serenoiia/projectTech/assets/118215949/748ad3c1-059f-47da-8e8c-21efce47006f">

De code taal die ze hervoor gebruiken is `cURL` dus niet iets wat bij mij bekend is. Het is blijkbaar een command line tool en data voor url's. In elk geval dat staat op hun site meer dan dat kan ik er niet uithalen. Verder kan je via de API meerdere artiesten selecteren maar ik probeer de documentatie ervan te begrijpen maar voor mij is het heel onduidelijk hoe je het nou gebruikt. Daarnaast heb je een maximum van 50 ID oftewel 50 artiesten en het liefst heb ik er meer.

**Bronnen:** <br>
Getting started: https://developer.spotify.com/documentation/web-api/tutorials/getting-started<br>
Client Credentials Flow: https://developer.spotify.com/documentation/web-api/tutorials/client-credentials-flow<br>
cURL: https://curl.se <br>
Artists: https://developer.spotify.com/documentation/web-api/reference/get-multiple-artists 

<br>

### Genius 
Voor Genius heb je net zoals bij Spotify een account nodig om de API te kunnen laten werken. Ook hier maak je een App en krijg je een `client_id` en `client_secret`  die je gaat gebruiken om je site te herkennen. Alleen hier heb je ook een `redirect_uri`.  Deze API gebruik `JSON` als response taal. En dit gebruiken we ook tijdens ons project en ben ik en beetje bekend mee. Hieronder staat een voorbeeld van hoe het gebruikt wordt:

```json
GET https://api.genius.com/web_pages/lookup?canonical_url=http://example.com
{
  "meta": {
    "status": 200
  },
  "response": {
    "web_page": {
      "annotation_count":7,
      "id": 1480,
      ...
    }
  }
}
```

Om data van een artiest te krijgen gebruik je hier de `GET /artists/:id`. Naast de ID moet je ook de text_format invullen. Om te zien welke dat zijn moet ik eerst een account aan maken. AN wat verder onderzoek ben ik erachter gekomen dat de volgende data opgehaald kan worden:
* Annotaties van lyrics aanpassen, markeren en bekijken
* Upvotes en Downvotes
* Diepere info van de lyrics annotaties
* Zoeken door de meta data van Genius.



**Bron:**<br>
Getting started: https://docs.genius.com/#/getting-started-h1 <br>
Authentication: https://docs.genius.com/#/authentication-h1 <br>
Artists: https://docs.genius.com/#artists-h2
4 primaire functies van genius API: https://rapidapi.com/blog/top-free-music-data-apis/

### Vergelijking
* Beide API's hebben een account nodig
* Van beide API's moet er een app gemaakt worden via hun account. 
* Spotify heeft een uitgebreidere uitleg en info.
* Genius heeft weinig uitleg en info
* Spotify gebruik sURL
* Genius gebruikt JSON
* Spotify heeft veel voorbeelden
* Genius zijn voorbeelden zie je alleen als je een account heb


### Gekozen API
Op dit moment denk ik dat ik toch voor de Spotify API ga. Voor beide API's heb ik toch een account nodig en moet het een app worden dus in dat geval verschilt het niet heel veel. Maar naar mijn mening is de Genius API meer voor muziek lyrics. Wat ook bijdraagt aan mijn keuze is dat er op YouTube zogoed als geen Genius API videos te vinden zijn maar wel genoeg van Spotify. Het nadeel is wel dat ik maar maximaal 50 artiesten kan gebruiken maar dan kan ik wel laten zien dat het werkt.




<hr>

Write about what client or third party you researched and why you used specific API's for your feature.

* What web API's did you find that could be implemented in your project?
* What third party API's did you find that could be implemented in your project? Why did you choose your specific API? Based on documentation? Based on ease of use?
* Did the API hav exactly the data you were looking for or did you need to combine multiple API calls?
* How does the web API work?
* If you are using a third-party API how does it work? Do you need extensive authentication to interact with it?