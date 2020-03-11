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

link naar de [project](https://github.com/MohamadAlGhorani/project-1-1920). 

# LocalStorage doet het niet