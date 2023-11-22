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