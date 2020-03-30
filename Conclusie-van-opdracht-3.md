Student kan de core functionaliteit van een use case doorgronden
Toegankelijkheid: De )user experience_ is goed
De core van mijn use case is dat de gebruiker eigen data kan opslaan om later terug komen en verdergaan en dat moet kunnen gebeuren zonder javascript. Daarom heb ik ervoor gezorgd dat alles op de server opgeslagen wordt.
Daarnaast heb ik het ervaring verdeeld naar drie stappen, namelijk het inloggen stap met je student nummer, het enquete en Bedankt pagina zodat het helemaal duidelijk wordt voor de gebruiker wat van hem verwacht is.

Het oplossing van de core functionaliteit staat in mijn readme uitgelegd. 
 
Student kan uitleggen wat Progressive enhancement is. 
Waarom Progressive Enhancement en wat is het eigenlijk.
Het is dat je als designer of developer gaat focussen op het content van de website "content first" en je gaat sterven om deze content voor alle gebruiker beschikbaar maakt zodat iedereen iets met je content kan doen. Daarna kan je bedenken hoe je het mooi en fancy kan zijn voor de gebruiker met mooi en fancy apparaten.
Het nut hiervan dat je zoveel mogelijk users bereikt omdat je je website overal werkt zelfs alleen met html dus kan op elke mogelijke browser werken. 

Student laat zien hoe Progressive Enhancement toe te passen in Web Development
Je kunt Progressive Enhancement toepassen in de web door een paar stappen te volgen:
- je moet weten wat is je core functionaliteit is in je website.
- kijk goed naar de gebruiker en weet waarom hij/zij naar je website komt.
- probeer de eerste twee stappen bereikbaar maken voor elke gebruiker dus met semantische html als het mogelijk is.
- Daarna voeg een laagje css zodat het usable wordt
- Uiteindelijk kan je het javascript laagje toevoegen om het fancy te maken voor de mensen die dat aankan.
Student kan uitleggen wat Feature detection is.

## Feature detection
Je kunt Feature detection gebruiken om te detecteren of de browser of het apparaat iets ondersteund is in dat browser en je kunt het op twee plekken doen. In javascript en in Css in Java script kan je gebruik maken van 
```js 
if(){}else{}
``` 
if en else statements om te detecteren of iets bestaat bij de gebruiker bv:
```js
If(window.loaclaStorage){
   localStorage.getItem("data", myData)
}else {
   fetch(url)
}
```
En In css kan je gebruik maken van ```@support(feature){}``` je kunt een voorbeeld daarvan vinden in mijn Readme.md
