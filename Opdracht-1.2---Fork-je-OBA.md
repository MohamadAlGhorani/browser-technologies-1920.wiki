Voor deze opdracht ga ik de website van mijn [WAFS project](https://github.com/MohamadAlGhorani/web-app-from-scratch-1920) testen.

## Ik heb de website getest op 3 browsers getest op mijn eigen laptop macbook 2015 macOS Catalina 10.15

1- ```Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_3) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/80.0.3987.122 Safari/537.36``` dit is chrome browser op de macbook 2015 macOS Catalina 10.15 en de web-site werkt helemaal prima daar.

2- ```Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:73.0) Gecko/20100101 Firefox/73.0``` dit is firefox op macbook 2015 macOS Catalina 10.15 en de web-site doet het prima erop.

3- ```Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_3) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/13.0.5 Safari/605.1.15``` dit is safari op macbook 2015 macOS Catalina 10.15 en de web-site werkt daar prima.

## Daarnaast heb ik de web-site getest op een iPod touch 4th generation IOS version 6.0.1 (10A523)
```Mozilla/5.0 (iPod; CPU iPhone OS 6_0_1 like Mac OS X) AppleWebKit/536.26 (KHTML, like Gecko) Version/6.0 Mobile/10A523 Safari/8536.25``` Daar werkt de web-site niet omdat het javascript Daar niet werkt of te nieuw voor de iPod of Safari. Css werkt prima behalve background-image doet het niet.
- Oplossing is sever side rendering.

## Daarnaast heb ik de web-site getest op een iPad Air 2.
```Mozilla/5.0 (iPad; CPU OS 11_3 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/11.0 Mobile/15E148 Safari/604.1``` Daar werkt de site prima.

## Daarnaast heb ik de website getest op Revolution mobile: 
1- Browser```Mozilla/5.0 (Linux; Android 4.4.4; revolution Build/KTU84Q)AppleWebKit/537.36 (KHTML, like Gecko) Version/4.0 Chrome 33.0.0.0 Mobile Safari/537.35```
Daar werkt javascript niet maar css werkt wel behalve background-image.
- Oplossing is sever side rendering.

2- Chrome: ```Mozilla/5.0 (Linux; Android 4.4.4; revolution Build/KTU84Q)AppleWebKit/537.36 (KHTML, like Gecko) Chrome/74.0.3729.112 Chrome 33.0.0.0 Mobile Safari/537.35``` 
Daar werkt mijn web-site prima op.

## Screenreader ChromeVox:
Er zijn een paar issues tijden het ervaring van mijn website met screen reader:
1- Screen reader gaat niet naar de labels van de inputs omdat de input op ```display: none``` staan
- Oplossing hiervoor ```opacity: 0``` gebruiken inplaats van ```display: none```.

2 - screen reader leest niet de details pagina omdat hij de hele overzicht pagina eerst moet helemaal lezen want de overzicht pagina staat op ```opacity: 0```
- Oplossing hiervoor is het gebruiken van ```display: none ``` en ```display: block```

## Test op 8 features




