# 🔎 Analyseren

## Analysefase 1:
Voor deze leertaak hebben we een interactieve website gemaakt met gebruik van Node.js.
Ik heb alle visitekaartjes van Fdnd in een Squadpage geplaatst. Ik heb 3 schetsen gemaakt een 1 design gekozen. Ik heb gekozen om een Github page te maken waar iedereen visitekaartje met een link naar Github page. 
Vervolgens heb ik breakdown schets gemaakt en codes bij geschreven. 

## Analysefase 2:
Nadat ik design heb afgerond ben ik begonnen met coderen. Ik ben gestart met een simpel design en vervolgens gewerkt aan de server site. Als eerst heb ik de slides van de workshop doorgenomen, en wat meer info online gezocht betreft Node, Express, Ejs, Json-file.  


## Analysefase 3:
Ik heb alle visitekaartje gekoppeld aan hun GitHub pagina. Ik heb een filterfunctie geplaatst per squad en  een filter in een formulier zoekfunctie, zo kan je iedereen op voornaam zoeken. 



# 🎨Ontwerpen

Wij hebben eerst als groepje na de workshop onderwerpen op geschreven over Exact en Ambigue. Vervolgens heeft iedereen een onderwerp uitgekozen en individueel 6 schetsen gemaakt. Ik heb GitHub page nagemaakt met en filterfunctie en zoek functie om alle members op te zoeken vanuit database.

## 6 schetsen 
![D11A5173-7462-42B1-B0B4-57FA713673A7](https://user-images.githubusercontent.com/94745953/221194795-f718b5a5-2d49-41c0-84cf-6987556492ff.jpeg)
![FD3B3CD5-9F8F-475F-82A8-EA2A1184D7A4](https://user-images.githubusercontent.com/94745953/221194812-57f37d15-09b7-4450-9a0b-2e65ebff5e52.jpeg)

## Breakdown schets

![4E12C797-3CAB-4B8A-9EDB-BA11C9C0D476](https://user-images.githubusercontent.com/94745953/221202967-c3bbd82c-ef0c-499b-90a9-ea0634b0d13c.jpeg)
![7B13F0A0-4D68-4133-9E4B-31AC3417F4F7](https://user-images.githubusercontent.com/94745953/221202976-8d7dec6d-50c1-4aba-bf74-01d86f926e9e.jpeg)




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