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

Wij hebben eerst als groepje na de workshop onderwerpen op geschreven over Exact en Ambigue. Vervolgens heeft iedereen een onderwerp uitgekozen en daar 6 schetsen gemaakt, uiteindelijk heeft iedereen een 1 onderwerp gekozen. Ik heb gekozen voor een squadpage en heb Github nagemaakt. Ik heb een uitgebreide schets gemaakt met filtersysteem. 


(sketches moet ik nog plaatsten)






# 🛠Bouwen


## Index ejs:

Zoek en filter functie client site:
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


## Node:
Zoek en filter functie Server site 
```
app.get('/', (request, response) => { // '/' route die je maakt voor een nieuw pagina
  console.log(request.query.squad);

  let slug = request.query.squad || 'squad-a-2022'; // request squad en anders default op squad a
  let orderBy = request.query.orderBy || 'name'; // sorteer op naam functie
  let squadUrl = url + slug + '?orderBy=' + orderBy + '&direction=ASC'; //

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

# 👥Testen