# Progressive Enhancement

Progressive Enhancement zorgt ervoor dat een website er op moderne browsers gelikt uitziet en goed functioneert, terwijl het ook op oudere browsers op een eenvoudige manier werkt. Het is dus bruikbaar op oudere browsers terwijl je op moderne browsers de volledige ervaring krijgt dankzij de UX die daar is geladen UX. Bijvoorbeeld bij het webfonts daar wordt vaak een of meerdere backups aangegeven zoals 'Open Sans', sans-serif.

Hoe het in elkaar zit is dat je begint met de plain HTML. Daarbovenop voeg je CSS toe om het geheel mooi vorm te geven. Daarna voeg je JavaScript toe wat de _functionality laag_ is om extra functionaliteit toe te voegen. Als voorbeeld kan je met alleen HTML en CSS kan je menu maken en laten functioneren maar doormiddel van JavaScript eraan toe te voegen zorg je ervoor dat het menu in- en uitklapt.

Een andere toepassing van Progressive Enhancement is voor het tonen van errors/foutmeldingen. Bijvoorbeeld als een browser geen video ondersteunt dat er dan een tekst verschijnen met de melding "Your browser does not support the video tag". Of als JavaScript vereist is dat er dan een bericht wordt weergegeven van "You need to enable JavaScript to run this app". 

<br>

# Mijn progressive enhancement

## Formulieren
Bij de formulieren van mijn feature heb ik Progressive Enhancement toegepast. Dit heb ik gedaan zodat het formulier leesbaar en bruikbaar blijft ook al ontbreekt de css of de JavaScript. Tijdens een van de les kwam Mark Bakker met de opmerking dat je om je input velden een form kan zetten en een border en omheen kan krijgen als de css niet werkt. Daarnaast kan je om het formulier input een Fieldset en Legend gebruiken zodat er een border eromheen komt en een kleine title erboven. Ik heb ervoor gezorgd dat de fietste en legend alleen zichtbaar zijn als de CSS niet werkt. Dit heb ik toegepast bij elk formulier dat ik gebruik.

![Form fields without css](https://github.com/Serenoiia/projectTech/assets/118215949/8d1fa18f-5a73-4d36-91ab-db28f999d6e7)


## Image uploader
Voor mijn feature heb ik nog een 2e progressive enhancement gebruikt. Deze is voor de foto uploader. Als de CSS en JavaScript het doet krijg je een voorbeeld te zien van de foto die je hebt geüpload. Hierdoor krijgt de gebruiker inzicht of het is gelukt en welke foto die heeft gekozen. Als de CSS niet werkt zie je ook nog een knop met bestand kiezen en dat je geen bestand heb gekozen. En zodra je een foot upload krijg je de bestandsnaam te zien en de geplande foto. Wat wel jammer is dat als je geen JavaScript hebt de preview niet meer kan zien. En als Zowel CSS als JavaScript het niet doet dan krijg je weer de button te zien met bestand uploaden en de bestands naam die je hebt geüpload.

### Met css en javaScript & Zonder css
![Met css en javaScript  en zonder css](https://github.com/Serenoiia/projectTech/assets/118215949/75f770bb-7918-45f8-b8e7-1443708bcd1b)

### Zonder JavaScript & Zonder javaScript en CSS
![Zonder JavaScript en Zonder javaScript en CSS](https://github.com/Serenoiia/projectTech/assets/118215949/4717235d-0088-4d83-bfbe-42e6607bc3f6)