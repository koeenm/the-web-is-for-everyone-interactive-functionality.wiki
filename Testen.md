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

Op een Nokia met windows 8 moet je, wanneer je je link van je website invult eerst nog handmatig de http veranderen naar een https link. Anders laad de website niet.

