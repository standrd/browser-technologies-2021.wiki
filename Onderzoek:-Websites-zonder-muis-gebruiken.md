# Websites gebruiken zonder muis of trackpad

### Sites
Voor dit onderzoek ga ik de volgende sites analyseren:
* [stackoverflow.com](https://stackoverflow.com/)
* [binance.com](https://www.binance.com/)
* [Cafe 't Centrum](https://www.centrumdeweere.nl/)

### Wat zijn problemen die voorkomen als een website niet goed toetsenbord toegankelijk is?
* Als elementen geen outline meer krijgen als je er naartoe tabt, kun je niet weten waar op de pagina je bent
* Als de navigatie door de pagina niet op de goede volgerde staat, is het lastig te komen waar je wilt komen
* Geen 'skip to main content' bij een lange navigatie kan vervelend zijn

Om het ontbreken van muis of trackpad te testen, ga ik per site een doel opzetten die ik wil bereiken door alleen met mijn toetsenbord te navigeren.

### stackoverflow.com
Op [deze](https://stackoverflow.com/questions/39837289/simple-issue-with-typescript-and-vscode) Stackoverflow post, is mijn doel om het antwoord op de vraag te bereiken met het toetsenbord en het antwoord te upvoten.

![nav](https://i.imgur.com/sTAaIP0.png)

Allereerst begon ik te tabben, en doorliep ik de gehele nav bar. Toen hoopte ik terecht te komen in de content, maar kwam ik terecht in de sidenav:

![side-nav](https://i.imgur.com/QPKvhXH.png)

Na deze te doorlopen kwam ik dan wel in de main content. Hier was heel fijn doorheen te tabben, en uiteindelijk kwam ik ook erg gemakkelijk bij de upvote button terecht. Door op enter te klikken, kon ik de post upvoten:

![stackoverflow upvote](https://media0.giphy.com/media/K2YMESVAYtJrtipiLB/giphy.gif)

Op de manier kon ik vrijwel alles gebruiken: weliswaar niet heel prettig in gebruik, maar het lukte wel.

* Het zou handig zijn als er bij stackoverflow een 'skip to content' link zou zijn aan het begin

### binance.com
Op [deze](https://www.binance.com/en/trade/BTC_USDT?layout=basic) pagina van Binance, waar je dingen kunt kopen en verkopen, wil ik zien of het mogelijk is om te kopen door alleen mijn toetsenbord te gebruiken.

Tot mijn verbazing ging dit erg gemakkelijk. Mijn doel was veel sneller bereikt dan bij het voorbeeld van stackoverflow. Binance heeft duidelijk nagedacht wat de belangrijkste flow is in de website. 2 tabjes in de site en ik was bij het formulier waar ik wilde zijn:

![binance](https://media2.giphy.com/media/VkKBp3I4yN71CVlZMg/giphy.gif)

### centrumdeweere.nl
Ik kom vaak alleen op de website van het café om de menukaart van tevoren te bekijken. Dit ga ik nu proberen te doen met alleen mijn toetsenbord.

![no states](https://media1.giphy.com/media/xgaWw1cGwaxUUwkMfb/giphy.gif)

Ik had geen idee waar ik op de website was. Er was geen enkele state / manier om te zien waar ik was. Ik weet dat ik links onderin kan kijken naar de link, maar dat zou niet nodig mogen zijn. Hier is duidelijk nog veel te winnen op het gebied van CSS states.

* CSS hover/select states en outlines zijn er niet om weggelaten te worden!

## Conclusie
De twee grote sites, Binance en Stackoverflow, hebben hun kleurgebruik en toetsenbord navigatie goed in de hand. Vooral Binance sprong er voor mij uit wat betreft toetsenbord navigatie. Dit komt wellicht ook doordat het eigenlijk maar 1 hoofdtaak heeft: crypto kopen of verkopen.
De website van een lokaal café bij mij in de buurt was duidelijk de minste. Voor de toetsenbord navigatie ontbraken hover states, waardoor ik niet wist waar op de pagina ik bezig was.

## Wat is erg belangrijk om op te lossen?
* Skip to content link
* Outline/selection states
* Belangrijkste taak moet snel te bereiken zijn

### Bronnen
* [Keyboard Accessibility](https://webaim.org/techniques/keyboard/)
