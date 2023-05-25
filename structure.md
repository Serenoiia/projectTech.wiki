# Application Structure


## Client / server flow
Wat hier gebeurd is dat op de client side 4 pagina's zijn met formulier elementen. De data hiervan wordt pas geladen na de laatste stap. Om dit mogelijk te maken wordt de data wel gepost op de server maar het wordt op de volgende pagina als hidden gezet in de HTML. Hierdoor is het voor de client side niet zichtbaar maar is de data wel verzameld. Pas als het laatste formulier is ingevuld wordt de data opgeslagen in de date base waarvan de data vervolgens op de profiel pagina wordt weergeven.

![client : server flow](https://github.com/Serenoiia/projectTech/assets/118215949/50124595-5cc8-4d98-aeb2-6096808efb93)

<br>

## Welke data wordt er verzameld
In mijn feature gebruik ik verschillende inputs waarvan de data wordt opgeslagen. Deze data wordt uiteindelijk weergegeven op de profielpagina met uitzondering van het email adres en de telefoonnummer aangezien dat persoonlijke informatie is. 
De volgende data wordt verzameld:
* Gebruikersnaam
* Geboorte datum/Leeftijd
* Telefoon nummer
* Aangevinkt artists en bands
* Profiel foto
* About me tekst

<hr>

Write about how you structured your server and the client / server flow.

* How does the client / server flow work in your application?
* What data gets send form the client to the server? 
* What do you do with the data on the server? (clean / filter etc.)
* How did you structure your routes (did you mvc)?