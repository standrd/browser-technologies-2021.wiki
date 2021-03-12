# Kleur

Kleur is zoals Peter Paul zei een erg ingewikkeld onderwerp als het gaat om progressive enhancement. Het heeft veel aspecten, zoals kleurenblindheid, operating system en techniek om kleur te renderen (CMYK, HSL, RGB).

### Sites
Voor dit onderzoek ga ik de volgende sites analyseren:
* [stackoverflow.com](https://stackoverflow.com/)
* [binance.com](https://www.binance.com/)
* [Cafe 't Centrum](https://www.centrumdeweere.nl/)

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

Hier is kleur essentieel om te begrijpen welke de gouden, zilveren en bronzen medaille voorstelt. Zij zouden hier ook een 1, 2 en 3 neer kunnen zetten in de cirkel.

#### Contrast
Het contrast van het deel waar related posts staan met het aantal upvotes, is niet volgens WCAG standaarden:
![contrast](https://i.imgur.com/YzE09ak.png)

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

#### Contrast
Het menu heeft alleen voldoende contrast als deze minimaal 18pt tekstgrootte zou hebben. Dit is wel het geval, maar bij sommige plaatjes is het contrast nog minder, dus zal dit ook niet voldoen aan WCAG standaarden.
![wcag](https://i.imgur.com/hVUg2Vd.png)

* Achter het menu zou het best een solide kleur kunnen zitten die voor een duidelijk contrast zorgt
* Hover/select states moeten duidelijk zichtbaar zijn

## Conclusie
Voor Binance geldt dat er duidelijk is gelet op kleurgebruik, omdat zij naast een kleur vaak ook een icoon (denk aan + of - voor prijs daling of stijging) gebruiken. Voor Stackoverflow was over het algemeen de site vriendelijk voor mensen die kleurenblind zijn, maar in de details kan het beter. De site van mijn lokale restaurant is duidelijk niet bedacht op mensen die kleurenblind zijn: states zijn niet duidelijk aangegeven en dingen vallen weg tegen de achtergrond.

## Wat is erg belangrijk om op te lossen?
* Hover/select states moeten duidelijk zichtbaar zijn
* Als kleur bepalend is om iets te begrijpen, zorg voor een alternatief

### Bronnen
* [Toptal colorblind checker](https://www.toptal.com/designers/colorfilter/)
* [Contrast checker WCAG](https://contrastchecker.com/)