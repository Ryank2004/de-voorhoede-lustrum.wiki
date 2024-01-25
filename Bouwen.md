## Mobile First

**Aanpak** <br>

Deze sprint moeten we mobile first beginnen. Ik deed dit al bij mijn voorgaande projecten.<br>
Van De Voorhoede hebben we 2 design gekregen. Een voor mobiel en een voor desktop. Declan had mij het advies gegeven om het design op te delen in sections en per section aan de slag te gaan. Hij zei ook dat als hij dit zou doen, dan met het moeilijkste zou beginnen. Dit heb ik niet gedaan. Ik begon met de eerste section van de 9. Het design wat ik heb gekregen is 480 pixels breed. Ik wil alleen dat mijn website fluid is als het kleiner of groter word geschaald.
<br>

**Bouwen** <br>

Ik begon met het schrijven van custom properties. Dit zorgt voor een DRY code. Het werkt ook sneller en ik hoef mezelf minder te herhalen. Zo weet ik ook dat alle headings dezelfde grootte hebben. Dit geldt ook voor de kleuren.

```css

* {
  margin: 0;
  padding: 0;
  font-size: 1rem;
  box-sizing: border-box;
}

:root {
    --backgroundColor:#FFFECA;
    --primaryTextBtnColor:#0000FF;
    --yellowTextBackground:#FFE400;
    --lightTextBackground:rgba(255, 255, 255, 1);
}

body {
    font-family: "Inter", sans-serif;
    background-color: var(--backgroundColor);
}

h1 {
    font-weight: 700;
    font-size: 2.4375rem;
    line-height: 2.75rem;
    font-style: normal;
    padding-top: 0.62rem;
    color: var(--primaryTextBtnColor);
}

h2 {
    font-size: 1.5rem;
    font-style: normal;
    font-weight: 700;
    line-height: 1.8125rem;
}
p {
    font-size: 1.125rem;
    font-style: normal;
    font-weight: 300;
    line-height: 1.5625rem;
}

.button {
    border: none;
    border-radius: 0.3125rem;
    background: var(--html-blue, #00F);
    color: white;
    text-decoration: none;
    padding: 0.425rem .8rem;
    justify-content: center;
    align-items: center;
    gap: 0.625rem;
    font-style: normal;
    font-weight: 300;
    line-height: 1.25rem;
    margin-bottom: 1.5rem;
    margin-top: 1rem;
} 

```

**CSS Nesting**
<br>
Ik maak gebruik van CSS nesting. Nesting in CSS verwijst naar het binnen elkaar plaatsen van CSS-selectors, op een manier die de HTML-structuur nabootst. Ik vind dit netter en zo kan je elke section mooi dichtklappen voor overzicht.

```css 
.introCard {
    max-width: 27.625rem;
    overflow: hidden;
    margin: auto;


    & .introCardImageContainer {
        position: relative;
        width: 100%;
    }

    & .introCardImage {
        width: 100%;
        display: block;
        height: auto;
    }

    & .introCardTitle {
        position: absolute;
        bottom: 0;
        right: 0;
        background: white;
        color: var(--primaryTextBtnColor);
        padding-left: 1.63rem;
        padding-top: 0.94rem;
        padding-right: 0.81rem;
        padding-bottom: 0.44rem;
}

```


## Interactie mobiel

**Back to top**

In het design wat ik heb gekregen van De Voorhoede kan je zien dat de mobiele layout een stuk langer is dan de desktop. Daarom ga ik een "back to top" button bouwen. Dit is een knop voor op lange pagina's waarmee je weer helemaal bovenaan de pagina komt. Ik wil dat deze knop ook weer smooth omhoog gaat, alsof je snel terug scrolled. Je kan mijn Wireflow bij mijn "Ontwerpen" pagina vinden. Hier zie je hoe de interactie precies zal plaatsvinden.

**Bouwen van de interactie**

Het bouwen verliep erg soepel. Ik moest alleen even wat dingen opzoeken over scroll functies. Ik begreep het vrij snel en ging er mee aan de slag. <br>

Het window object staat eigenlijk voor je browser window. Ik gebruik hier eigenlijk 2 keer if en else. Dit doe ik, omdat de button alleen zichtbaar moet zijn voor mobiel. Dat is de eerste if en else. Wanneer de window kleiner is dan 720px speel zich de tweede if else functie af. Is het scherm groter dan 720px? Dan blijft display: none. 

De tweede if else is scrollY functie. Dit houd in dat wanneer je meer dan 1000 pixels naar beneden hebt gescrolled de display op flex gaat. Oftewel de button komt tevoorschijn. Je kan het ook aanpassen dat de button eerder zichtbaar is, maar ik heb bewust voor 1000 gekozen.

``` JavaScript

var backToTop = document.querySelector(".backToTop");

 function checkHeight() {
    if(window.innerWidth <= 720) {
      if(window.scrollY > 1000) {
        backToTop.style.display = "flex";
      } else {
        backToTop.style.display = "none";
      }
    } else {
      backToTop.style.display = "none";
    }
  }
  
  backToTop.addEventListener("click", () => {
    window.scrollTo({
      top: 0,
      behavior: "smooth"
    });
  });

```

Met de Eventlistener click gebruik ik weer het window object en zeg met scrollTo waar de window heen moet scrollen. Ik zeg top: 0, want dat betekend dat hij weer helemaal omhoog gaat. Met behavior: smooth zorg je voor een soort scroll animatie. Dit ziet er beter uit dan dat je er weer in een keer bent.


## Bouwen Tablet layout

Om te beginnen met het bouwen van de tablet variant kies ik een breakpoint uit van mijn website. De mobiele versie is fluid, maar op een gegeven moment is het niet meer mooi. Dat is mijn breakpoint. Ik moet daarmee een media query schrijven. Alles wat ik hierin codeer overschrijft de eerder gecodeerde code. Dit geld natuurlijk alleen als de schermgrootte dan ook groter is dan het breakpoint. 

```css 

@media screen and (min-width: 720px) {


    .button {
        border-radius: 0.5rem;
        padding: 0.550rem 1rem;
        font-size: 1.1rem;
    }
```

Op deze manier ben ik elke section weer langsgegaan. Ik vond het soms wel lastig hoe ik mijn eerder geschreven code moest aanpassen om te voldoen aan mijn nieuwe design. Ik heb namelijk bij mobiel heel veel precieze margins en padding gebruikt. Nu moet ik dat ook meenemen in mijn nieuwe code. Ik had achteraf beter moeten vooruit denken aan mijn andere designs.

De tijdlijn maken voor de grotere schermen was erg lastig

## Bouwen desktop layout

Ik liep
