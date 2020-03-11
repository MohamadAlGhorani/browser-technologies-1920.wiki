# Muis/Trackpad werkt niet

## Waar moet je opletten als je je website wil laten doen met de toetsenbord.

1- Schrijf semantisch HTML.

2- Gebruik a tag (link) voor links.

3- Maak gebruik van tab-index attribute.

3- Als je een single web app hebt zorg dan dat je de section die toggled op display none en block zet en niet op opacity of visibility. want als je gaat tappen dan kun je nog steeds door de elements heen kan navigeren die niet op display none staan.

## Ik heb mijn project 1 onderzocht en getest. 

### Bevindingen en issues die gefixt moeten worden.
De web-site werkt prima met de toetsenbord en je kunt nog steeds de web-site bedienen zonder muis of trackpad.
behalve dat de toggle tussen de section met visibility hidden en visible is gedaan en dat moet omgeschreven naar display none en block zodat je alleen kan tappen op de elementen die zichtbaar zijn.

* De website kan bediend worden met emoties en gezicht daarom is de website accessible voor iedereen die emoties kan tonen. Je hebt geen muis ervoor nodig. 

### Via Internet Explorer zonder muis, de toetsen en sneltoetsen

* Alt + home  sneltoets: Ga direct naar de ingestelde startpagina
* Pijl omhoog/omlaag toets:  Langzaam scrollen door de geopende website
* Ctrl N  sneltoets: Open een nieuwe Internet Explorer pagina
* Escape toets: Geeft de adresbalk vrij om een nieuwe url in te voeren
* F5 toets: Ververst de huidige pagina
* F11 toets: Wisselen tussen het volledige scherm en het normale scherm
* Ctrl P sneltoets: Druk de internetpagina af met de printer
* Tab toets: Blader door alle hyperlinks op de pagina, druk op 'enter' om een hyperlink te openen
* Page up/down toets: Snel omhoog of omlaag scrollen
* Backspace toets: Ga terug naar de vorige pagina
* Ctrl + B sneltoets: Bewerk de lijst met favorieten
* Ctrl F  sneltoets: Zoeken op de pagina
* Ctrl W sneltoets: Sluit de huidige internetpagina
* Ctrl P sneltoets: Druk de internetpagina af met de printer

link naar de [project](https://github.com/MohamadAlGhorani/project-1-1920). 

# LocalStorage doet het niet

Om je localStorage in Chrome uit te zetten moet je dan naar advanced settings => site settings => Cookies and site data en dan Allow sites to save and read cookie data (recommended) uitzetten.

zo kan je interneten met je localStorage uitgezet zodat je kan testen of de web-site het nog doet zonder localStorage. 

Het beste is dat je geen localStorage gebruikt. of altijd een fallback functie die de data weer ophaalt als de localStorage het niet doet.

je kunt het doen als 
```js
If(localStorage.getItem("iets")){
logica
}
else{
logica
}
```
[Artikel over localStorage en waarom moeten developers stoppen met localStorage gebruiken](https://dev.to/rdegges/please-stop-using-local-storage-1i04)