# Notities week 1

### Is Progressive Enhancement Dead Yet?
* Als je een skateboard hebt met een stuur, werkt hij ook nog als je het stuur eraf haalt
* Dit soort metaforen kunnen helpen om progressive enhancement uit te leggen
* CSS '@supports' property
* Basic layout moet goed zijn
* Tab interfaces zijn slecht
* Unprogressive none enhancement: soms is een enhancement geen enhancement

### Wat zouden metaforen voor PE kunnen zijn?
* Electrische fiets: als de accu leeg is kun je nog steeds fietsen

## Wat is progressive enhancement? (in eigen woorden)
Progressive enhancement zorgt ervoor dat een website/app toegankelijk is voor iedereen, in elke situatie. Het past zich aan aan de omstandigheden en vangen eventuele (tijdelijke) beperkingen van de gebruiker robuust op.
Er zijn hier volgens mij 4 punten erg belangrijk in:
* Browser
De browser bevat verschillende features. Veel browsers zijn niet hetzelfde: zo bevatten sommige bepaalde features wél, en andere juist niet. Als je progressive enhancement goed uitvoert, houd je rekening met deze verschillen en gebruik je in CSS bijvoorbeeld de @supports query, en voor je Javascript bijvoorbeeld 'type="module"' voor moderne browsers.
* Visuele beperkingen
Je mag er niet van uitgaan dat je gebruiker alles goed ziet, of de website überhaupt kan zien. Ten eerste zorg je voor goed contrast, en ten tweede zorg je ervoor dat je HTML zo is opgebouwd dat een screenreader daar met gemak logisch doorheen kan gaan.
* Lichamelijke beperkingen
Een gebruiker kan (tijdelijk) beperkt zijn in zijn/haar motoriek. Ook dit is een reden om de website werkend te maken via alleen het toetsenbord.
* Internetsnelheid
Als door een slechte internetverbinding een de CSS en/of javascript niet ingeladen kunnen worden, moet de gebruiker alsnog de taak kunnen uitvoeren waarvoor die gekomen is.

Progressive enhancement is een totaal pakket dat tegenwoordig een website nog speciaal maakt, terwijl het idealiter eigenlijk de norm zou moeten zijn van het web. 

Dit zegt W3C, een organisatie die vergevorderd is als het gaat om toegankelijkheid van het web, over wat PE is: "You start by establishing a basic level of user experience that all browsers will be able to provide when rendering your web site, but you also build in more advanced functionality that will automatically be available to browsers that can use it." 

Aaron Gustafson beschrijft 3 lagen waarnaar gekeken moet worden als het gaat om progressive enhancement. Als metafoor gebruikt hij hier een M&M. De noot is de content: vooral de basis, HTML. Dan is een coating van chocola: CSS en als laatste een harde schil: Javascript.

- [Understanding Progressive Enhancement](https://alistapart.com/article/understandingprogressiveenhancement/) (Aaron Gustafson)
- [W3C over PE](https://www.w3.org/wiki/Graceful_degradation_versus_progressive_enhancement)

### Hoe kun je testen of een website progressive enhanced is?
Je kunt een website testen op progressive enhancement, door stukje bij beetje dingen uit te schakelen.
1. **Allereerst de CSS weghalen door dit in de head te verwijderen:**

![delete css](https://i.imgur.com/3AMvnzr.png)

Kun je nog steeds de belangrijke taak uitvoeren die je kwam doen, ondanks dat de CSS weg is?

2. **Javascript verwijderen op dezelfde manier:** kun je nog steeds dat formulier versturen? Is de slideshow nu scrollable, of kom je erachter dat deze alleen werkt mbv Javascript?

3. **Website laden met een slechte internetverbinding:** worden de belangrijke dingen eerst geladen?
4. **Bekijk de website op verschillende browsers:** werken bepaalde dingen alleen op bepaalde browsers?
5. **Bekijk de website op een mobiel apparaat:** zijn de juiste concessies gemaakt? Is wat je ziet datgene wat je zou verwachten op een kleiner scherm?