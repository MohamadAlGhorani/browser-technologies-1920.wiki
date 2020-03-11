# Muis/Trackpad werkt niet

## Waar moet je opletten als je je website wil laten doen met de toetsenbord.

1- Schrijf semantisch HTML.

2- Gebruik a tag (link) voor links.

3- Maak gebruik van tabindex attribute.

- A negative value (usually tabindex="-1") means that the element is not reachable via sequential keyboard navigation, but could be focused with Javascript or visually. It's mostly useful to create accessible widgets with JavaScript. You can observe the Tabindex Accessibility example below to clear confusion.
A negative value is useful when you have off-screen content that appears on a specific event. The user won't be able to focus any element with a negative tabindex using the keyboard, but a script can do so by calling the focus() method.

- tabindex="0" means that the element should be focusable in sequential keyboard navigation, but its order is defined by the document's source order.
A positive value means the element should be focusable in sequential keyboard navigation, with its order defined by the value of the number. That is, tabindex="4" is focused before tabindex="5", but after tabindex="3". If multiple elements share the same positive tabindex value, their order relative to each other follows their position in the document source. The maximum value for tabindex is 32767. If not specified, it takes the default value 0.

4- Als je een single web app hebt zorg dan dat je de section die toggled op display none en block zet en niet op opacity of visibility. want als je gaat tappen dan kun je nog steeds door de elements heen kan navigeren die niet op display none staan.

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

Om je localStorage in Chrome uit te zetten moet je dan naar advanced settings => site settings => Cookies and site data => Allow sites to save and read cookie data (recommended) uitzetten.

zo kan je interneten met je localStorage uitgezet zodat je kan testen of de web-site het nog doet zonder localStorage. 
### Waarom geen localStorage
* LocalStorage is niet veilig.
* je kan alleen 5MB in de localStorage neerzetten.
* je kan alleen tekst in de localStorage neerzetten en dat is useless.

Het beste is dat je geen localStorage gebruikt. of altijd een fallback functie die de data weer ophaalt als de localStorage het niet doet.
Maar wat kan je dan doen als je geen localStorage wil gebruiken.

- Wanneer de gebruiker inlogt op je site kan je een session aanmaken voor de gebruiker en kan je dan in cryptographically signed cookie data opslaan. 

- Make sure that whatever cookie library your web framework uses is setting the httpOnly cookie flag. This flag makes it impossible for a browser to read any cookies, which is required in order to safely use server-side sessions with cookies.

- Make sure that your cookie library also sets the SameSite=strict cookie flag (to prevent CSRF attacks), as well as the secure=true flag (to ensure cookies can only be set over an encrypted connection).

- Each time a user makes a request to your site, use their session ID (extracted from the cookie they send to you) to retrieve their account details from either a database or a cache (depending on how large your website is)

- Once you have the user's account info pulled up and verified, feel free to pull any associated sensitive data along with it

- This pattern is simple, straightforward, and most importantly: secure. And yes, you can most definitely scale up a large website using this pattern.

[Artikel over localStorage en waarom moeten developers stoppen met localStorage gebruiken](https://dev.to/rdegges/please-stop-using-local-storage-1i04)

