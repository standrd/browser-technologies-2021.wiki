# Kleur & muis/trackpad: wat als deze onderdelen niet werken zoals je zou willen?

Kleur is zoals PPK zei een erg ingewikkeld onderwerp als het gaat om progressive enhancement. Het heeft veel aspecten, zoals kleurenblindheid, operating system en techniek om kleur te renderen (CMYK, HSL, RGB).

Voor muis/trackpad zal het rechtlijniger zijn: als deze niet werken, zal het toetsenbord de functionaliteit over moeten nemen. In hoeverre zijn de websites die ik ga onderzoeken dan nog functioneel?

### Sites
Voor dit onderzoek ga ik de volgende sites analyseren:
* [stackoverflow.com](https://stackoverflow.com/)
* [binance.com](https://www.binance.com/)
* [Cafe 't Centrum](https://www.centrumdeweere.nl/)

## Kleur
Om kleuren te analyseren, ga ik kleurenblindheid (rood/groen, blauw/geel & alle vormen) testen met behulp [van deze site](https://www.toptal.com/designers/colorfilter/) en extension voor Chrome: RGBlind.

![rgblind](https://i.imgur.com/3iMQUhy.png)

### stackoverflow.com
#### Kleurenblindheid
**Rood - Groen kleurenblindheid:**

![rood-groen stackoverflow](https://i.imgur.com/C0fhxcL.png)

Voor de content van de website, is onderscheid tussen rood/groen niet erg van belang op Stackoverflow. Je ziet dat de contrasten goed behouden blijven, en dat is het belangrijkste in dit geval.

**Totale kleurenblindheid:**

![Totale kleurenblindheid stackoverflow](https://i.imgur.com/evz0b7c.png)

Ook voor mensen die totaal kleurenblind zijn, is stackoverflow toegankelijk. Het enige waar niet goed over is nagedacht is dit onderdeel:

![achievement](https://i.imgur.com/jgaC6Mo.png)

Hier is kleur essentieel om te begrijpen welke de gouden, zilveren en bronzen medaille voorstelt.

### binance.com
#### Kleurenblindheid
**Rood - Groen kleurenblindheid:**

![rood-groen kleurenblind binance](https://i.imgur.com/I4j8JSO.png)

De kleuren rood & groen zijn heel erg belangrijk om stijging of daling van koersen snel in de gaten te hebben. Binance heeft bij de dagelijkse verandering wel een + of een - neergezet, dus voor iemand die kleurenblind is is het mogelijk om dit te gebruiken.

**Totale kleurenblindheid:**

![Totale kleurenblindheid binance](https://i.imgur.com/4lDWBvN.png)

In dit geval is het voor iemand die totaal kleurenblind is hetzelfde geval als de rood-groen kleurenblinden: de + en - voor de daily change kunnen helpen om het doel toch te behalen.

### centrumdeweere.nl
Normale view:

![normaal](https://i.imgur.com/GYybYlQ.jpg)

#### Kleurenblindheid
**Rood - Groen kleurenblindheid:**

![rood-groen kleurenblind centrum](https://i.imgur.com/iAcKpZT.jpg)

Menu valt weg doordat de accentkleur bijna hetzelfde wordt als de afbeelding die daar achter staat. Het contrast is bij sommige afbeeldingen normaal ook al niet zo sterk. Voor kleurenblinden wordt dit nadeel dan nog eens extra versterkt.

**Totale kleurenblindheid:**

![Totale kleurenblindheid centrum](https://i.imgur.com/tAA4Wny.png)

Aan de rechterkant van deze afbeelding, zie je dat het geselecteerde menu item helemaal niet meer te zien is. Voor 100% kleurenblinden is dit het geval op deze website.


## Muis/trackpad
Om het ontbreken van muis of trackpad te testen, ga ik per site een doel opzetten die ik wil bereiken door alleen met mijn toetsenbord te navigeren.

### stackoverflow.com
Op [deze](https://stackoverflow.com/questions/39837289/simple-issue-with-typescript-and-vscode) Stackoverflow post, is mijn doel om het antwoord op de vraag te bereiken met het toetsenbord en het antwoord te upvoten.

![nav](https://i.imgur.com/sTAaIP0.png)

Allereerst begon ik te tabben, en doorliep ik de gehele nav bar. Toen hoopte ik terecht te komen in de content, maar kwam ik terecht in de sidenav:

![side-nav](https://i.imgur.com/QPKvhXH.png)

Na deze te doorlopen kwam ik dan wel in de main content. Hier was heel fijn doorheen te tabben, en uiteindelijk kwam ik ook erg gemakkelijk bij de upvote button terecht. Door op enter te klikken, kon ik de post upvoten:

![stackoverflow upvote](https://media0.giphy.com/media/K2YMESVAYtJrtipiLB/giphy.gif)

Op de manier kon ik vrijwel alles gebruiken: weliswaar niet heel prettig in gebruik, maar het lukte wel.

### binance.com
Op [deze](https://www.binance.com/en/trade/BTC_USDT?layout=basic) pagina van Binance, waar je dingen kunt kopen en verkopen, wil ik zien of het mogelijk is om te kopen door alleen mijn toetsenbord te gebruiken.

Tot mijn verbazing ging dit erg gemakkelijk. Mijn doel was veel sneller bereikt dan bij het voorbeeld van stackoverflow. Binance heeft duidelijk nagedacht wat de belangrijkste flow is in de website. 2 tabjes in de site en ik was bij het formulier waar ik wilde zijn:

![binance](https://media2.giphy.com/media/VkKBp3I4yN71CVlZMg/giphy.gif)

### centrumdeweere.nl
Ik kom vaak alleen op de website van het café om de menukaart van tevoren te bekijken. Dit ga ik nu proberen te doen met alleen mijn toetsenbord.

![no states](https://media1.giphy.com/media/xgaWw1cGwaxUUwkMfb/giphy.gif)

Ik had geen idee waar ik op de website was. Er was geen enkele state / manier om te zien waar ik was. Ik weet dat ik links onderin kan kijken naar de link, maar dat zou niet nodig mogen zijn. Hier is duidelijk nog veel te winnen op het gebied van CSS states.

## Conclusie

De twee grote sites, Binance en Stackoverflow, hebben hun kleurgebruik en toetsenbord navigatie goed in de hand. Vooral Binance sprong er voor mij uit wat betreft toetsenbord navigatie. Dit komt wellicht ook doordat het eigenlijk maar 1 hoofdtaak heeft: crypto kopen of verkopen.
De website van een lokaal café bij mij in de buurt was duidelijk de minste. Er is niet goed genoeg gekeken naar contrast, en voor de toetsenbord navigatie ontbraken hover states, waardoor ik niet wist waar op de pagina ik bezig was.