# Inleiding

Deze opdrachtgever is niet zo goed in staat te organiseren en plannen. We hadden op 14 maart afgesproken om op 4 april om 10:00 bij De Hallen weer langs te gaan, om hier dan vervolgens 'feedback' te krijgen op ons werk. Op 2 april kregen wij te horen via een bericht op Teams dat ze deze afspraak moesten verzetten omdat er iets anders belangrijker was. Er werd voorgesteld in het assessment week een ontmoeting in te plannen, maar daar hadden wij niet zo veel aan, dus zouden we met zijn allen op 4 april toch langs kunnen komen tussen 14:00 en 16:00. Maar na dit afgesproken te hebben werd de afspraak weer verzet, deze keer naar een online meeting op 4 april om 15:00. 

Dit heeft er voor geresulteerd dat ik niet het gevoel heb dat we uberhaupt worden geapprecieerd, en ik heb na ervaring van de vorige keer niet het gevoel dat het mijn tijd waard zou zijn aangezien de feedback heel erg gelimiteerd was.

Daarom heb ik aan anderen gevraagd om hulp bij de feedback te krijgen en daar heb ik wel veel uit gekregen:

# Feedback

Als eerste schreef Sammy en heel uitgebreide issue, met daarin verschillende dingen die ze aansneed:


### Link naar deze issue:
https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/issues/4

In dit volgende stukjes zijn een paar links te vinden. Deze linken naar stukjes code en zijn als code snippets te zien wanneer je er op klikt, of wanneer je de issue opent die hier boven gelinkt staat

<article>

### Vormgeving
* Vormgeving ziet er goed uit. kan op sommige plekken alleen nog wat padding gebruiken.

<img width=600 src="https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/assets/144009778/50a9d875-2b93-4b35-84bc-e59abaef9561">

* Heel vet! formuliertje? even traantje leggen zo goed. 
* verschillende pagina's aan de praat gekregen lekker bezig!
* Responsive? bravo

![](https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExM2Z3cGxrdjg0MHo4bzM5c3U2M3h5ZTB0M2JqZWRzdjhheDM5bXZpciZlcD12MV9naWZzX3NlYXJjaCZjdD1n/hTgeSxaiyvYK4/giphy.gif)

### Code
#### [`server.js`](https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/blob/main/server.js)
* Is helemaal goed te begrijpen ook erg overzichtelijk

#### [`index.ejs`](https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/blob/main/views/index.ejs)
https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/blob/0217c67287c53fb0fecbd8f465c5b331b6ed66e4/views/index.ejs#L4-L8
* `section`? Een section begint met een heading, je zou moeten kijken of je dit element wilt vervangen met een `div` of een `article`

#### [`faq.ejs`](https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/blob/main/views/faq.ejs)
https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/blob/0217c67287c53fb0fecbd8f465c5b331b6ed66e4/views/faq.ejs#L17-L23

* Waarom maak je hier gebruik van `<style>`? Hiervoor heb je het [style.css](https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/blob/main/public/style.css) file voor


#### [`style.css`](https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/blob/main/public/style.css)
* `@font-face` moet altijd bovenaan. Dit is het allereerste wat je wilt importeren wanneer je een pagina opent. 

https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/blob/0217c67287c53fb0fecbd8f465c5b331b6ed66e4/public/style.css#L15-L17

* Je doet veel met css nesting, lekker bezig. Het enige wat ik nog zou meegeven is om eerste de basis elementen te stijlen. Je hebt bijvoorbeeld nu een stijlen voor een `h1` in een `header`, maar hoe ziet een `h1` op zichzelf eruit? Ik zou dat de volgende keer eerst stijlen, waarna je dus binnen die stijlen kan werken. Maar dan heb je teminste een goede basis. In mijn [`css`](https://github.com/SamaraFellaDina/the-web-is-for-everyone-interactive-functionality/blob/main/public/style.css#L41-L55) doe ik het ook al een beetje, maar zo zou je het misschien de volgende keer kunnen aanpakken. More DRY :) 
https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/blob/0217c67287c53fb0fecbd8f465c5b331b6ed66e4/public/style.css#L38-L51

* Misschien de `@media` op een plek zetten? Zet ze anders helemaal beneden, teminste als je een algemene verdeling wilt maken ervan. Maar dit is ook prima.

</article>

Als eerste schreef ze over de padding bij mijn formulier, ze heeft een goed punt hier mee en dit heb ik gelijk verbeterd:

<img width=600 src="https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/assets/144009715/ef878234-22f2-42fb-9a7a-49ce470a5d44">

Hierna kwam ze met een code foutje. Dit was een vrij lullige fout, omdat ik dit al meerdere keren heb gehoord:

#### [`index.ejs`](https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/blob/main/views/index.ejs)
https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/blob/0217c67287c53fb0fecbd8f465c5b331b6ed66e4/views/index.ejs#L4-L8
* `section`? Een section begint met een heading, je zou moeten kijken of je dit element wilt vervangen met een `div` of een `article`

Ze suggereerde hier een div of een article element van te maken. En ik heb er een article element van gemaakt.

Ook heb ik iets gestyled in mijn html binnen een bepaalde partial. Ik heb dit gedaan omdat dit mijn handiger leek aangezien ik dit stukje styling alleen voor deze pagina nodig heb.


### User test

Ik ben samen met mijn moeder gaan kijken naar hoe zij de site zou gebruiken en of er genoeg logica in zit dat hij makkelijk te gebruiken is. Ik heb meerdere punten gevonden waar verbetering in zat.

#### Detailpagina

Als allereerste was het handig dat, wanneer je op een overzichtspagina bent je niet alleen op de knop 'meer informatie' hoeft te klikken, maar je kan op het hele kaartje klikken om vervolgens door te worden gestuurd naar de detailpagina:

<img width=600 src="https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/assets/144009715/fff9b214-ef35-4c0e-8ff6-510197aba9de">

Hierna was er wel een klein 'probleempje'. 

Wanneer je op de detailpagina was zou je een knop verwachten die je kan gebruiken om te reageren op een initiatief. Zodat er een manier is om contact op te nemen en/of op de advertentie te reageren of beantwoorden. Want nu is het nog een beetje vaag om te weten waar je dit zou kunnen doen.

Ook was er niet genoeg padding onderaan, waardoor het leek alsof je niet alle informatie kreeg:

![image](https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/assets/144009715/a67ee5b8-4b10-4d56-993e-b63605efcabb)

Het gaat hier om de padding onderaan. Ik heb dit na dit gehoord te hebben veranderd:

![image](https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/assets/144009715/1fc4047c-26cb-4470-b098-3ba365debe3d)


#### Vragenlijst

Hierbij waren er wat meer opstoppingen. Mijn moeder heeft wel ervaringen met vragenlijsten maken en ze kwam hier met meerdere goede punten die ik zelf nog niet had bedacht of echt bij had stilgestaan.

Als eerste puntje heb ik een dropdown:

![image](https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/assets/144009715/b88e31a6-0ca1-4f80-9ecb-854d806f68ab)

Hier staat al Westerpark geselecteerd, maar hierdoor zouden mensen snel geneigd kunnen zijn deze vraag over te slaan omdat er al een optie staat. Hierdoor kan ik in plaats daarvan beter eerst een placeholder neer kunnen zetten waarin staat 'Kies' of iets dergelijks. Hierdoor gaan mensen zelf al echt een buurt uitzoeken en minder snel deze vraag over het hoofd zien.

Het was erg goed dat wanneer je een datum wilde uit kiezen, je gelijk een kalender optie krijgt: 

![image](https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/assets/144009715/a80cc570-35cf-43a3-a9d0-d3fb5bd91c3c)

Dit maakt het invullen een stuk betrouwbaarder want het kan nu eigenlijk niet mis gaan.

Ook zou het 'hou zou je je initiatief uitgebreid uitleggen?' vrij dubbelop kunnen zijn en daardoor niet ingevuld worden:

![image](https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/assets/144009715/d0e9759c-2cbc-427b-bf39-6c57270c8749)

Dit heb ik dus veranderd naar:

![image](https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/assets/144009715/d98e1c65-2f4a-4559-b44c-4611f853fcb3)

In dit nieuwe deel is de 'uitgebreidere' uitleg niet meer required, omdat dit soms gewoon niet nodig is. Ook staat er nu alleen of je nog meer zou kunnen toelichten, wat dus betekend dat je niet dubbelop dingen zou hoeven te schrijven.

Tot slot is een sterretje heel handig, waarmee je aangeeft of je een veld verplicht moet invullen. Eerst had ik dit niet en was dit dus onduidelijk, maar nu heb ik overal waar het nodig is een sterretje achter de vraag gezet:

![image](https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/assets/144009715/efeac7d1-8446-4c95-8cff-e21757d0e22f)





