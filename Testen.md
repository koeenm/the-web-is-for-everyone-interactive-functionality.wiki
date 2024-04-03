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

![image](https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/assets/144009715/4e9e7b17-1e2e-48dd-8b79-28781de22dcd)

![image](https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/assets/144009715/7e8a6451-d1a4-462d-98f0-734f4b3e9d95)

![image](https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/assets/144009715/c86edc16-30f4-4da6-8233-748fc2a063c1)

![image](https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/assets/144009715/819d5934-befb-428c-901d-b51f4e81a602)

![image](https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/assets/144009715/a8fc3453-e874-4fe6-8872-831b6d91cd05)

![image](https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/assets/144009715/463e90e0-58e7-45c1-95b8-c5a9e264ab5f)

![image](https://github.com/koeenm/the-web-is-for-everyone-interactive-functionality/assets/144009715/602d6011-982c-4fab-9e1f-10af45ad70da)


