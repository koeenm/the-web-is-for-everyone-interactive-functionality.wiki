# Inleiding

Ik heb mijn basis layout, dus mijn header en andere partials, overgenomen van afgelopen sprint. Hierbij heb ik een form partial toegevoegd waarin ik een formulier ging maken.

## Dialog

Ik wilde graag door middel van een dialog mijn form maken, dan word jee door het formulier geleid, je kan dan niks vergeten in te vullen omdat je pas word doorgestuurd naar het volgende vraagstuk wanneer je de vorige hebt geopend:

We beginnen met de zero state, dit is de state van de website of, in dit geval het component, wanneer je de website opent.
<img width=600 src="https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/assets/144009715/ba4737ce-5f98-48d9-aa50-ec63fe91500e">
<img width=600 src="https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/assets/144009715/29e62746-d58f-4a20-8e7d-7bf4c23ee07b">
<img width=600 src="https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/assets/144009715/986f1043-88c7-455f-b934-ca44f66ca7c1">

En als laatste heb je de succes state, deze word getoond wanneer je de volledige vragenlijst hebt voltooid.

<img width=600 src="https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/assets/144009715/c6e797b9-07a6-4133-a1db-ef9f6cbd1e81">

Het voert nu nog niks door en ik heb nog niet alle css gedaan, maar hij begint vorm te krijgen. 

``` html
<section class="aanvraag-dialogs">
    <form action="" method="dialog" class="aanmeld-form">
        <!-- algemene eerste stap, voor zowel vraag als aanbod -->
        <dialog class="aanvraag">
            <form>
                <fieldset>
                    <h3>Stap 1</h3>
                    <p>Wat wil je?</p>
                    <label><input type="radio">Vraag</label>
                    <label><input type="radio">Aanbod</label>
                    <!-- <button>Terug</button> -->
                    <button class="next-step">Volgende</button>
                </fieldset>
            </form>
        </dialog>
```

Ik heb om de fieldset heen een dialog geplaatst, waardoor hij als een dialog, of een pop up kan functioneren. Daarna heb ik met behulp van javascript de 'volgende' knop werkende weten te krijgen:

``` js
aanvraagBtn.addEventListener('click', function() {
    aanvraag[0].showModal();
});

nextBtns.forEach((btn, index) => {
    btn.addEventListener('click', function(){
        aanvraag[index].close();

        if (index + 1 < aanvraag.length) {
            aanvraag[index + 1].showModal();
        }
    });
});
```

Deze code is niet zo heel lastig, maar het voor elkaar krijgen om de 'vorige' knop te laten werken is blijkbaar een stuk lastiger;

``` js
previousBtns.forEach((btn, index) => {
    btn.addEventListener('click', function() {
        aanvraag[index].close();

        if (index >= 0 < aanvraag.length) {
            aanvraag[index - 1].showModal();
        }
    });
});
``` 
Als ik naar deze code kijk dan zou ik denken, dit is vrijwel hetzelfde als wanneer je op de 'volgende' knop wilt klikken, er staat 'index - 1' wat er dus naar duidt dat hij 1 dialog terug moet gaan. Maar dit blijkt niet het geval, hij gaat 2 dialogs terug en ik zie dat de :backdrop die ik heb toegevoegd 2x zo vel word. Wat er op duidt dat er 2 dialogs tegelijkertijd zijn geactiveerd.

De ::backdrop:

``` css 
::backdrop {
    backdrop-filter: blur(0.5em);
}
```

## FAQ

Bij de deeltaak Progressive Enhancement heb ik mij laten inspireren door de faq opdracht. Hierbij kan je op een 'details' element klikken waarna er een 'summary' element word getoond: 

![image](https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/assets/144009715/67b09879-3f17-4925-bc1c-f0662085dd6d)

Dit is vrij makkelijk te maken met html:

``` html
<article>
    <details><summary> Wat kan ik met deze website?</summary>
    <p>Met deze website kan je verschillende initiatieven opzoeken, als jezelf op zoek bent naar een dienst dan kan je hier naar zoeken, maar je kan ook jezelf aanmelden om een dienst te vervullen.</p> 
    </details>

    <details><summary> Waar kan ik mezelf aanmelden?</summary>
    <p>Op de <a href="/aanmelden">Aanmelden pagina</a> kun je de gegevens van jou aangeboden, of gevraagde dienst invullen. Hierna zullen wij aan de slag gaan om deze aanvraag of aanbod te verwerken en zullen we deze hierna op de website plaatsen.</p> 
    </details>
</article>
```

Nu ziet het er nog niet zo mooi uit:

![image](https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/assets/144009715/f7ed617c-e901-4e6e-b20e-c0ce151f99ca)

Maar met css kan je dit mooi vormgeven waardoor het en beter te gebruiken is en het er gewoon mooier uit ziet:

``` css
    details {
        padding: 1em;
        margin-block: 1em;
        border: 2px solid var(--colorOne);
        border-radius: 0.5em;
        width: fit-content;
        cursor: pointer;
        font-weight: 500;
        max-width: 45em;
    }

    summary {
        color: var(--colorOne);
    }

    details[open] {
        border: none;
        padding: 0;
    }

    details[open] p {
        padding: 1em;
        border-radius: 0 0.5em 0.5em 0.5em;
        margin: 0;
    }

    details[open] p,
    details[open] summary {
        background-color: var(--colorOne);
        color: var(--colorTwo);

        a {
        color: blue;
        text-decoration: underline;
    }
    }

    details[open] summary {
        border-radius: 0.5em 0.5em 0 0;
        width: fit-content;
        padding: 1em;
        color: var(--colorTwo);
    }
```
 

## Database koppelen

Met Directus ondersteun je de website, hiermee kan je informatie en data ophalen uit de database

### Server.js

Om deze informatie te gebruiken moet je deze data fetchen uit de database: 

``` js
// Importeer de zelfgemaakte functie fetchJson uit de ./helpers map
import fetchJson from './helpers/fetch-json.js'
```

Als eerste importeer je de fetchJson functie uit de ./helpers map, deze zorgt ervoor dat je data kan fetchen

Hierna kan je routes gaan schrijven om pagina's te gaan linken:

``` js
// GET routes
app.get('/', function(request, response) {
    response.render('index')
})

app.get('/vraag', function (request, response) {
 
  // Hier haal je de url op en maak je er een
  // Json file van ipv een link. Waarna
  // het wordt vernoemd naar apiData
  fetchJson(apiUrl).then((apiData) => {

      // Deze info wordt daarna
      // meegegeven aan de toegewezen EJS
      response.render('vraag', {
        // .data is belangrijk om er bij te schrijven
        // alle id's zijn een soort van mappen, en door .data te schrijven ga je eigenlijk een map 'dieper'
          initiatiefVraag: apiData.data
      })
      console.log(apiData)
    })
  })
```

Een `GET` route betekend dat je informatie `ophaalt`. Daarna schrijf je na `app.get('/',` de / linkt in dit geval naar de homepagina, en in het geval bij `app.get('/vraag',` linkt deze naar de 'vraag' pagina.

``` js
app.get('/',
```

Daarna schrijf je de functie:

``` js 
app.get('/', function(request, response) {
```

Hier vraag je een request aan, wat betekend dat je informatie aanvraagd, dus ophaald. En dat je hier ook reactie op krijgt, dus dat de informatie moet worden ingeladen (`response`)


Hierna `fetch` je de informatie, dus je haalt de informatie op.

``` js
  fetchJson(apiUrl).then((apiData) => {
```

`apiUrl` staat gelinkt naar de link van de database, wat ik eerder al heb gedefinieerd:

``` js
const apiUrl = 'https://fdnd-agency.directus.app/items/dh_services'
```

Het `.then((apiData)` zorgt ervoor dat `apiData` alles voor .then definieerd. Dus wanneer je `apiData` schrijft staat er eigenlijk `fetchJson(apiUrl)`.


Hierna geef je deze informatie mee aan de toegewezen ejs bestand:

``` js
      response.render('vraag', {
```

`('vraag',` staat dus eigenlijk voor vraag.ejs, of hoe je ejs bestand heet in dit geval.

        // .data is belangrijk om er bij te schrijven
        // alle id's zijn een soort van mappen, en door .data te schrijven ga je eigenlijk een map 'dieper'
          initiatiefVraag: apiData.data

Hierna het laatste deel van de functie;

``` js
      initiatiefVraag: apiData.data
```

Dit stukje betekend dat wanneer je `initiatiefVraag` schrijft er eigenlijk `apiData.data` staat.

In dit geval is het belangrijk om .data er bij te schrijven. Je zit standaard in een array, en wanneer je .data schrijft, definieer je binnen het object. Waardoor je dus waardes krijgt zoals de titel en de descriptie etc.

### ejs bestand

Naast je server.js moet je ejs bestand ook goed staan om de data op je site te tonen:

``` html
    <ul class="card-list">
        <% initiatiefVraag.forEach(vraag => {
            { %>
            <li class="card">
                <a href="/detail/<%=vraag.id%>">
               <h2> <%=vraag.title%> </h2>
               <% if (vraag.image) { %>
                <img src="https://fdnd-agency.directus.app/assets/<%= vraag.image %>" alt="<%- vraag.title %>">
            <% } %>     
                </a>           
            </li>
        <% }
        }) %>
    </ul>
```

Ik wil dat ik alle initiatieven ophaal die in de database staan, dus gebruik ik daar een forEach functie voor:

``` html
        <% initiatiefVraag.forEach(vraag => {
```

`initiatiefVraag` haal ik op uit de server.js, daarna kan je voor elke `vraag` informatie ophalen. Ik heb in dit geval de titel en het plaatje dat er bij hoort opgehaald:

``` html
               <h2> <%=vraag.title%> </h2>
               <% if (vraag.image) { %>
                <img src="https://fdnd-agency.directus.app/assets/<%= vraag.image %>" alt="<%- vraag.title %>">
            <% } %>    
```

### Doorlinken naar detailpagina

Ik heb in de `<li>` die ik voor mijn forEach heb gebruikt een `<a>` gezet, zodat je wanneer je op het kaartje klikt je word doorgestuurd naar de detailpagina.

``` html
                <a href="/detail/<%=vraag.id%>">
```

Eerst schrijf je /detail, wat refereert naar de detail pagina, en daarna schrijf ik `<%=vraag.id%> wat er voor zorgt dat je het specifieke id ophaalt van het kaartje waar je op hebt geklikt.





