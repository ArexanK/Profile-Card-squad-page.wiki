

# 🛠Bouwen

# Bouwfase 1:

Ik heb eerst logo met zoek functie en filter functies gemaakt. 

## Index ejs- client site Zoek en Filter functie:

```
<%- include('./partials/head') %>

<header>
  <nav>
    <img class="logo" src="/9919.png" /> <form method="get" action="/">
      <input type="text" class="search" name="name" />
      <input type="submit" value="search" />

      <input type="radio" id="squadpage-a" name="squad" value="squad-a-2022" />
      
      <label for="squadpage-a">Squad A</label><br />

      <input type="radio" id="squadpage-b" name="squad" value="squad-b-2022" />
      <label for="squadpage-b">Squad B</label><br />
      
      <input type="radio" id="squadpage-c" name="squad" value="squat-c-2022" />
      
      <label for="squadpage-c">Squad C</label>
    </form>

<%- include('./partials/foot') %>
```



## Node serversite Zoek en Filter functie:
```
app.get('/', (request, response) => { // '/' route die je maakt voor een nieuw pagina
  console.log(request.query.squad);

  let slug = request.query.squad || 'squad-a-2022'; // request squad en anders default op squad a
  let orderBy = request.query.orderBy || 'name'; // sorteer op naam functie
  let squadUrl = url + slug + '?orderBy=' + orderBy + '&direction=ASC'; //

 
```

# Bouwfase 2:
## Visitekaartje info en route naar githubhandle met data van JSON file.

# Bouwfase 3: 
 ## Cards
```
<h3>Pinned</h3>
    <% squad.members.forEach(member => { %>
    <!--van elk member info uit JSON file halen-->
    <article>
      <a href="/members?member=<%= member.id %>">
        <!--met member id code alle info verzamelen-->
        <% if (member.avatar) { %>
        <!--Avatar vanuit Json file halen-->
        <img
          src="<%= member.avatar %>"
          alt="De avatar van <%= member.name %>"
        />
        <% }else{ %>
        <!-- geen avatar dan een placeholder avatar image gebruiken-->
        <img src="/astro-mona.jpeg" alt="Placeholder avatar" />
        <% } %>

        <h2><%= member.name %> <%= member.prefix %> <%= member.surname %></h2>
        <!--member naam prefix en surname uit json file roepen-->
      </a>
    </article>
    <% }) %>
  ```

## Node 

```
 fetchJson(squadUrl).then((data) => {
    let dataClone = structuredClone(data);

    // 1) als request.query.name bestaat
    if (request.query.name) {
      // 2) Filter dan uit de data alle mensen die niet dat deel in hun naam hebben
      dataClone.squad.members = dataClone.squad.members.filter(function (member) {
        // 3 zoekfunctie  op naam+ achternaam. (hoofdlettergevoelig in script.js geplaatst)
        return member.name.includes(request.query.name) || member.surname.includes(request.query.name)
      })
    }

    response.render('index', dataClone)
  });
})
```








# 📌Integreren
Ik heb een cyclic account aangemaakt en gekoppeld aan mijn GitHub, repository squadpage live gezet en link op GitHub gekoppeld. 

# 👥Testen
Ik heb op de vrijdag tijdens code/design review getest, medestudenten hebben issues ingeschoten. 