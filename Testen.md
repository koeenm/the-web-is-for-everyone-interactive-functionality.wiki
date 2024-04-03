## Lighthouse test

Om er achter te komen of een webbrowser enthousiast is over de bouw van mijn website heb ik een Lighthouse test gedaan. Hieruit kreeg ik een score van 90, met als grootste probleem dat mijn kleuren niet een hoog genoeg contrast hadden. Dit is niet optimaal voor een eindgebruiker die bijvoorbeeld kleurenblind is of niet goed ziet. Maar dit is gelukkig ook vrij simpel op te lossen door het contrast gewoon te vergroten.

<img width=600 src="https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/assets/144009715/1bb9936b-9f88-4722-8ab3-9ac86216f678">

<img width=600 src="https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/assets/144009715/298ba9a2-6274-45aa-8bf0-fd82210feeea">

Verder kreeg ik geen resultaten uit mijn Lighthouse test, maar heeft deze wel aangeraad handmatige testen te doen:

Ik kan op desktop goed door de website tabben. De focus states zijn goed te zien, wel is een kaartje op de overzichtspagina drie dubbel te tappen. Ook is hij op kleiner scherm, waar er een uitklapbaar menu is, niet zo goed te tabben. Hij wilt niet op het hamburger menu tabben.

Dit komt omdat dit een < div > is en geen < a >. Ik ben er samen met Joost, Sammy en Wing achter gekomen dat je zo'n hamburger icoontje het beste met een < a > kan maken. Hierna kan je dit met een :target in css een uitklapbaar menu van maken. Dan maak je een deeplink van je hamburger menu. Dit is een goede oplossing omdat dit goed te tabben is.

## Eindgebruiker

De doelgroep van mijn website zijn alle mensen uit Amsterdam West. Wat dus betekend dat de leeftijd kan varieren van heel jong tot heel oud. Maar over het algemeen weten oude mensen websites minder goed te gebruiken dan jongere mensen. Waardoor je alles heel erg duidelijk moet aangeven en het zo gebruiksvriendelijk mogelijk moet maken.

## Device test

Ik heb mijn website op verschillende apparaten getest. Om een beetje te kunnen begrijpen hoe oudere apparaten, die mogelijk word gebruikt door gebruikers van mijn website, mijn site tonen.

### Nokia

Op een Nokia met windows 8 moet je, wanneer je je link van je website invult eerst nog handmatig de http veranderen naar een https link. Anders laad de website niet.

<section>

Je ziet gelijk dat de css niet goed word getoond. Display flex word niet herkend, en javascript werkt ook niet. Dus staat het menu onder elkaar. Al is dit niet een heel groot probleem aangezien je de navigatie nog steeds goed kan gebruiken. 

<img height=600 src="https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/assets/144009715/4e9e7b17-1e2e-48dd-8b79-28781de22dcd">

Wanneer je naar een overzichts pagina gaat word alle informatie gewoon als normaal geladen, op het plaatje na. Nog steeds kan je begrijpen waar het om gaat omdat de titel van het initiatief nog steeds word laten zien.

<img height=600 src="https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/assets/144009715/7e8a6451-d1a4-462d-98f0-734f4b3e9d95">

Ook is de detail pagina goed en overzichtelijk. En mist als enige het plaatje. De informatie is goed te zien en duidelijk te lezen. 

<img height=600 src="https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/assets/144009715/c86edc16-30f4-4da6-8233-748fc2a063c1">

Bij de veelgestelde vragen is het anders dan op een moderner apparaat. Ik heb gebruik gemaakt van een < details > en < summary >. Op dit oude apparaat word de uitleg van mijn summary in een keer getoond, maar wanneer je dit op een moderner apparaat opent, moet je eerst op de summary klikken, waarna de volgende informatie word getoond.

<img height=600 src="https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/assets/144009715/819d5934-befb-428c-901d-b51f4e81a602">

Ook werkt op oude apparaten dialog niet. Hij toont gelijk de vragenlijst vanuit mijn dialog, wat goed is zodat de website nog steeds bruikbaar is, ookal herkend hij niet de dialog.

<img height=600 src="https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/assets/144009715/a8fc3453-e874-4fe6-8872-831b6d91cd05">

Ook word mijn losse vragenlijst goed getoond, de styling is er niet, maar door de 'core functionality' van mijn website. Dus een goed opgebouwde html, is deze pagina nog steeds goed te gebruiken.

<img height=600 src="https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/assets/144009715/463e90e0-58e7-45c1-95b8-c5a9e264ab5f">

<img height=600 src="https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/assets/144009715/602d6011-982c-4fab-9e1f-10af45ad70da">

</section>

### iPod

<section>

Ik heb ook mijn website op een oude iPod uitgetest. Deze werkte wat minder goed dan op de Nokia. Mijn hamburger menu word namelijk getoond, zonder dat het hamburger icoon te zien is. Dit is niet zo goed, want aangezien hij de hele breedte opneemt (ook al is dat niet goed te zien) kan je niet op de data klikken. Dit zorgt er voor dat je alleen de navigatie kan gebruiken, wat dus betekend dat je niet naar een detailpagina kan navigeren, dat je bij de veelgestelde vragen niet de uitleg van de summary kan openen, want een < details > en < summary > ondersteund deze iPod wel. Wat handig is te weten.

<img height=600 src="https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/assets/144009715/d5c5bd67-1537-45d1-91c9-12be1bc60440">

<img height=600 src="https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/assets/144009715/4d43d0bc-4d9d-40a0-85d2-c61fdb19b0d8">

<img height=600 src="https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/assets/144009715/7bd6264e-9ecb-451c-840e-2efe760baabf">

<img height=600 src="https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/assets/144009715/333954c4-3f57-4ee7-886f-206f36c411e3">

<img height=600 src="https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/assets/144009715/5b2a2e2a-004c-4e4b-b321-5c8e91fe6710">


</section>


