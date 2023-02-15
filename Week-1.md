# Week 1 opstarten

## 1e Voortgang

Ik heb gekozen voor de 2e case namelijk de **Interactieve vuurwerkshow**

### Ideeën

Ik heb zelf al wat ideeën dat zijn de volgende:

- Verschillende soorten vuurwerk laten afgaan als de gebruiker over een vuurwerkpijl heen hovert of erop klikt.
- Verschillende soorten vuurwerk pijlen maken/ontwerpen met CSS.
- Geluiden van het vuurwerk toevoegen?
- Allemaal verschillende soorten pijlen op de grond neerzetten.
- Klok laten aftellen tot 12 en dan vuurwerk laten afgaan

### Focus

- Animaties
- Pure CSS-afbeeldingen/ elementen

## Schetsen

![schets 1](https://github.com/EvaZ7/css-to-the-rescue-2223/blob/46a29d55cb7d6a7cd1070bfff96b69d33c086c32/wikiimages/Idee1.jpeg)

## Onderzoek

### Geluiden

Ik zou zelf graag de geluiden willen toevoegen aan de vuurwerkshow, maar omdat we bij deze opdracht geen JavaScript mogen gebruiken zou ik een andere oplossing moeten vinden.
Ik heb daarvoor het volgende gevonden.

[Playing sounds with CSS](https://css-tricks.com/playing-sounds-with-css/)

Hiermee kan ik dus een een audiobestand in mijn html toevoegen en te verbergen met CSS. Om hem vervolgens tevoorschijn te laten komen met CSS.

~~~ 
embed {
    display: none;
}
button:active + embed {
    display: block;
}
~~~

Als ik deze code gebruik vond ik alleen wel 1 probleem en dat is dat het html audio-element wel even kort in beeld komt. Ik heb het element toch weten te verbergen door een
~~~
visibility: hidden;
~~~
aan de knop toe te voegen als deze actief is.
