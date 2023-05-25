# Datamodel
Tijdens de Back-end les heeft Ivo mij heel erg opweg geholpen met hoe mijn database eruit zou kunnen zien en de werking ervan. Persoonlijk vind ik het nog heel erg lastig maar ik hoop na dit weekend mijn database aan de praat te krijgen.

![client : server flow](https://github.com/Serenoiia/projectTech/assets/118215949/446329af-bc7e-4cb5-8bcc-1c90632de24d)





# Database Structure - Huidige oplossing
Aangezien de deadline van Project tech eerder is dan die van Back-end heb ik nog niet mijn data base gedeelte klaar. Maar ik heb wel een tijdelijke oplossing met dummy data en data die nog in mijn server.js staan. 


### Dummy data voor je profiel
Wat ik hier heb gedaan is data opgeslagen om te laten zien op je profiel pagina.
Hiervoor heb ik een object gemaakt met de data.
```js
app.post('/profile',(req, res) => {
  res.render('profile.ejs');

  const profileData = {
    age: "22",
    username: "Serenoiia",
    bio: "Hii, I’m looking for people who want to go to sleep token with me",
  };

  res.render('profile', { profileData: profileData });
})
```

En hier laad ik de data met EJS in.
```html
    <section>
      <h1> <%= profileData.username %> </h1>
      <p> Welcome </p>
    </section>

    <section>
      <img src="<%= profileData.image %>"/>
      <P> <%= profileData.age %> years </P>
      <P> <%= profileData.bio %></P>
    </section>
```


### Lijst met de data van de artists & bands
Aangezien het mij niet is gelukt om de API van Spotify of Genius te installeren heb ik een array gemaakt met data van artiesten en bands. Ik heb ze een id, naam en image gegeven die je te zien krijg in de HTML.
```js
const artists = [
  {id:1, name: 'Sleep token', image: '/static/sleeptoken.jpg'},
  {id:2, name: 'PVRIS', image: '/static/pvris.jpg'},
  {id:3, name: 'Arctic monkeys', image: '/static/arcticmonkeys.jpg'},
  {id:4, name: 'Kovacs', image: '/static/kovacs.jpg'},
  {id:5, name: 'Melanie Martinez', image: '/static/melaniemartinez.jpg'},
  {id:6, name: 'Bring me the horizon', image: '/static/bmth.jpg'},
  {id:7, name: 'Doja Cat', image: '/static/dojacat.jpg'},
  {id:8, name: 'Grandson', image: '/static/grandson.jpg'},
  {id:9, name: 'Ashnikko', image: '/static/ashnikko.jpg'},
  {id:10, name: 'Inhaler', image: '/static/inhaler.jpg'},
  {id:11, name: 'NF', image: '/static/nf.jpg'},
  {id:12, name: 'Nothing but thieves', image: '/static/nbt.jpg'},
  {id:13, name: 'Cassyette', image: '/static/cassyette.jpg'},
  {id:14, name: 'Chase Atlantic', image: '/static/chaseatlantic.jpg'},
  {id:15, name: 'Palaye Royale', image: '/static/palayeroyale.jpg'},
  {id:16, name: 'Polyphia', image: '/static/polyphia.jpg'},
  {id:17, name: 'Maneskin', image: '/static/maneskin.jpg'},
  {id:18, name: 'Bad omens', image: '/static/badomens.jpg'},
];
```
Hoe ik het inlaad in de HTML
```html
        <ul>
          <% items.forEach(item => { %>
            <li>
              <img src="<%= item.image %>" alt="<%= item.name %>">
              <p><%= item.name %></p>
            </li>
          <% }); %>
        </ul>
```

# Database Structure - Oplossing
tekst


<hr>

Write about you modelled your database.

* What data types are you using based on your input fields?
* How did you structure your database (datamodel)?
* What does the document structure look like in MongoDB?
* Did you use multiple collections?

It can be helpful to visualize the database with diagrams or screenshots of your cluster.