# Web API's 
Een API oftewel _Application Programming Interface_ wordt gebruikt voor het uitwisselen van gegevens. Het biedt open-source interfacesdie gebruikt kunnen worden op browsers, smartphones, tablets en laptops. Stel dat je bijvoorbeeld het actuele weer wilt tonen. Dan kan je alles helemaal zelf uitvinden en er bloed zweet en tranen in stoppen om het werken te krijgen, of je kunt een bestaande API gebruiken waarin het weer al is geïmplementeerd, waardoor je het alleen maar hoeft te integreren.
Een APU werkt als volgt:
* Je stuurt dus een verzoek naar de webserver om de API te gebruiken. 
* De webserver verwerkt het verzoek en stuurt een reactie terug
* Het verzoek wordt getoond


Ik heb gekeken naar de lijst met [web-API's op Mozilla](https://developer.mozilla.org/en-US/docs/Web/API), maar ik kon geen geschikte API vinden die goed zou passen bij mijn feature en concept. Daarom ga ik me richten op het gebruik van Third party API's. Als ik later nog een API tegenkom die ik kan gebruiken, zal ik deze toevoegen. Als ik wat extra tijd over heb, zou ik eventueel een locatie kunnen toevoegen bij mijn feauture.

<br><br>
# Third party API's 
De naam zegt het al een beetje. De Third party API's halen data op van een externe database die door andere al zijn gemaakt en je leven een stuk makkelijker maken. Aangezien mijn concept gaat over concerten en ik in mijn feature een lijst met artiesten en band wil gebruiken ben ik opzoek gegaan naar een muziek API. Om dus zelf zo'n hele lijst te maken gaat mij veel werk kosten dus i9k ben opzoek gegaan. Al snel kwam ik de API van Spotify en Genius tegen. Maar nu is de vraag welke ga ik gebruiken en hoe zit het in elkaar?

### Spotify 
Door de [Spotify API](https://developer.spotify.com/documentation/web-api/tutorials/getting-started) kan je de meta data krijgen van de content, playlist aanpassen en maken, recommandaties krijgen en nummers afslepen. Hieruit kan ik dus een lijst halen van Artiesten ene bands vanwege de content meta data. Om deze date te krijgen moet je via je Spotify account een app maken en een access token aanvragen. Voor de Access token heb je een `client_id` en `client_secret` nodig van de app om het te kunnen laten werken. (zie diagram hieronder). <br><br>
<img width="40%" alt="auth-client-credentials" src="https://github.com/Serenoiia/projectTech/assets/118215949/748ad3c1-059f-47da-8e8c-21efce47006f">

De code taal die ze hervoor gebruiken is `cURL` dus niet iets wat bij mij bekend is. Het is blijkbaar een command line tool en data voor url's. In elk geval dat staat op hun site meer dan dat kan ik er niet uithalen. Verder kan je via de API meerdere artiesten selecteren maar ik probeer de documentatie ervan te begrijpen maar voor mij is het heel onduidelijk hoe je het nou gebruikt. Daarnaast heb je een maximum van 50 ID oftewel 50 artiesten en het liefst heb ik er meer.


<br>

### Genius 
Voor de [Genius API](https://docs.genius.com/#/getting-started-h1) heb je net zoals bij Spotify een account nodig om de API te kunnen laten werken. Ook hier maak je een App en krijg je een `client_id` en `client_secret`  die je gaat gebruiken om je site te herkennen. Alleen hier heb je ook een `redirect_uri`.  Deze API gebruik `JSON` als response taal. En dit gebruiken we ook tijdens ons project en ben ik en beetje bekend mee. Hieronder staat een voorbeeld van hoe het gebruikt wordt:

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


### Vergelijking
* Beide API's hebben een account nodig
* Van beide API's moet er een app gemaakt worden via hun account. 
* Spotify heeft een uitgebreidere uitleg en info.
* Genius heeft weinig uitleg en info
* Spotify gebruik CURL
* Genius gebruikt JSON
* Spotify heeft veel voorbeelden
* Genius zijn voorbeelden zie je alleen als je een account heb


### Gekozen API
Mijn plan was om voor de Spotify API te gaan maar tijdens het integreren ervan merkte ik dat het te complex en onduidelijk was voor mij om te begrijpen en te gebruiken. Zelfs na wat hulp werkte het nog steeds niet. Daarom besloot ik de Genius API te proberen te integreren, maar ook daar liep ik vast en het bleek te ingewikkeld te zijn. Mijn hoop om een API te kunnen gebruiken was al bijna weg. Gelukkig is het mij gelukt om de [Iframe API](https://developer.spotify.com/documentation/embeds/tutorials/using-the-iframe-api) van Spotify te gebruiken. Hoewel het niet precies is wat ik in gedachten had, werkt het wel en gebruik ik een API!

<hr>

Write about what client or third party you researched and why you used specific API's for your feature.

* What web API's did you find that could be implemented in your project?
* What third party API's did you find that could be implemented in your project? Why did you choose your specific API? Based on documentation? Based on ease of use?
* Did the API hav exactly the data you were looking for or did you need to combine multiple API calls?
* How does the web API work?
* If you are using a third-party API how does it work? Do you need extensive authentication to interact with it?