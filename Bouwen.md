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



