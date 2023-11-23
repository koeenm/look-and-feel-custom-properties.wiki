Ik heb in deze site dus een simpele header en een paar kaartjes gemaakt.

Ik was als eerst begonnen met de custom properties in de bijbehorende attribuut te zetten. Maar later besloot ik dit alleen te doen bij specifieke dingen. Zoals de kaartjes die ik heb gemaakt. Daarbij heb ik de breedte en hoogte gedefinieerd met custom properties die binnen het element zaten. De kleuren daarentegen heb ik bovenin de css in een :root gezet. Zodat ik die ten alle tijden makkelijk en snel kan gebruiken. Dat vind ik persoonlijk fijner werken.

``` CSS
    --cardWidth: 25vw;
    width: var(--cardWidth);
    --cardHeight: 65vh;
    height: var(--cardHeight);
```

``` CSS
:root {
    --mainColor: #46AA64;
    --primaireColor: #D4E9DB;
    --secundaireColor: #0A3250;
    --tertiaireColor: #fff;
    --quartaireColor: #DFE4E5
}
```

daarnaast heb ik ook een paar notities gemaakt in mijn css, met dingen die ik uittest, of heb getest, of gewoon voor overzicht:

``` CSS
    --cardWidth: 25vw; /* als ik deze property gebruik in een andere div of iets dergelijks, werkt deze property dan nog ? */
    /* nee het werkt niet in een andere div */
    width: var(--cardWidth);
```

``` CSS
/* begin kaartjes section */

.cards {
```

``` CSS
/* ik heb hier de "--spread" aangepast wanneer je over het kaartje hovered, terwijl ik de box-shadow alleen op de originele plek heb laten staan */

/* einde kaartjes section */
```

De /* begin/einde notities */ zorgen dat ik een betere en vooral duidelijkere css structuur heb in mijn document. Hierdoor weet ik waar bepaalde stukken in mijn css starten en eindigen. Voor de rest zorg ik er altijd voor dat mijn css op chronologische wijze met mijn html document mee gaat. Zodat ik nooit ver hoef te zoeken waar mijn css stukken staan als ik mijn html ernaast heb staan. Dit scheelt me veel tijd, dit kan je nog eens versnellen door notities te schrijven in je css waarin je beschrijft waar je stukken beginnen en eindigen.

daarnaast zorg ik dat de algemene stukken die ik door mijn hele site hetzelfde wil hebben bovenaan staan, dus bijvoorbeeld de standaard padding en margin waarden zet ik op 0 in '*'. En ik heb bovenin ook een :root staan die ik gebruik voor het kleurenthema.

``` CSS
.maincardshadow {
    --schaduw: 0px;
    box-shadow: 0 0 var(--schaduw) 0 black;
}

.maincardshadow:hover {
    --schaduw: 20px;
    --transitiontime: 200ms;
    transition-duration: var(--transitiontime);
}
```
in dit bovenstaande stukje css is te zien dat ik een custom property aanpas op basis van de staat van het element, terwijl de custom property al in een ander stukje staat. ik heb een custom property gemaakt voor een stukje in de eigenschap van de box-shadow. Standaard staat deze property op '0px', maar wanneer je over dit element hovered veranderd de property naar '20px' waardoor de schaduw beter zichtbaar word. Dit stukje property is maar 1 stukje van in de eigenschap van de box-shadow.