Om te kijken welke taken ik op mezelf kan leggen ging ik de website testen op preformance en Accessibility

## Kleuren contrast

1. <img width="858" alt="image" src="https://github.com/Davidvboxt/INK-Stage/assets/112856021/15a6146d-bdcf-4002-a031-ee2f12d335e8">

De kleur contrast is hier niet goed en voldoet niet aan de eisen. Ik heb hierdoor de tekst kleur veranderd van wit naar zwart. 

2. <img width="633" alt="image" src="https://github.com/Davidvboxt/INK-Stage/assets/112856021/765fe106-ccbd-4348-9246-3bf7f1cb0a35">

De kleur contrast is hier niet goed en voldoet niet aan de eisen. Ik heb hierdoor de tekst kleur veranderd van wit naar zwart. 

## Lighthouse test

<img width="617" alt="image" src="https://github.com/Davidvboxt/INK-Stage/assets/112856021/35de4305-3574-4b57-9b95-cd5987f6c2f4">

1. Om de links van hun website een betere beschrijving te geven moet ik een aria-label meegeven met de links

2. Lijsten bevatten niet alleen li-elementen en scriptondersteunende elementen script en template.

3. List items li are not contained within ul, ol or menu parent elements.

## A11Y project testen

### Inhoud

- [x] Gebruik duidelijke taal en vermijd stijlfiguren, idiomen en ingewikkelde metaforen.

- [x] **Zorg ervoor dat de inhoud van het button, a, en labelelement uniek en beschrijvend is.**

- [x] Gebruik links uitgelijnde tekst voor talen van links naar rechts ( LTR ) en rechts uitgelijnde tekst voor talen van rechts naar links ( RTL ).

### Globale code

- [x] Valideer uw HTML.

- [ ] **Gebruik een langattribuut voor het htmlelement.**

Dit helpt ondersteunende technologie, zoals schermlezers, om inhoud correct uit te spreken

- [x] Geef een unieke waarde op titlevoor elke pagina of weergave.

- [x] Zorg ervoor dat de viewport-zoom niet is uitgeschakeld.

- [x] Gebruik oriëntatiepuntelementen om belangrijke inhoudsregio's aan te duiden.

- [x] Zorg voor een lineaire contentstroom.

- [x] Vermijd het gebruik van het autofocuskenmerk.

- [x] Sta verlenging van sessietime-outs toe.

- [x] Tooltips voor attributen verwijderen title.

### Toetsenbord

- [x] Zorg ervoor dat er een zichtbare focusstijl is voor interactieve elementen waarnaar wordt genavigeerd via toetsenbordinvoer.

- [x] Controleer of de focusvolgorde van het toetsenbord overeenkomt met de visuele lay-out.

- [x] **Verwijder onzichtbare focusseerbare elementen.**

### Afbeeldingen

- [x] Zorg ervoor dat alle imgelementen een attribuut hebben alt.

- [x] Zorg ervoor dat decoratieve afbeeldingen null alt(lege) attribuutwaarden gebruiken.

- [x] Bied een tekstalternatief voor complexe afbeeldingen zoals diagrammen, grafieken en kaarten.

- [x] Voor afbeeldingen die tekst bevatten, zorg ervoor dat de alt-beschrijving de tekst van de afbeelding bevat.

### Koppen

- [x] Gebruik kopelementen om inhoud te introduceren.

- [ ] **Gebruik slechts één h1 element per pagina of weergave.**

Het h1element moet worden gebruikt om het hogere doel van de pagina of weergave te communiceren. Gebruik het element niet h1voor een kop die niet verandert tussen pagina's of weergaven (bijvoorbeeld de naam van de site).

In de about us page wordt er gebruikt gemaakt van meerdere h1 elementen.

- [x] Kopelementen moeten in een logische volgorde worden geschreven.

- [x] Sla kopniveaus niet over.

### Lijsten

- [x] Gebruik lijstelementen ( ol, ul, en dlelementen) voor lijstinhoud.

### Controles

- [ ] **Gebruik het a element voor links.**

Er worden buttons in de become sponsor page gebruikt voor links

Links moeten altijd een attribuut hebben href, zelfs als ze worden gebruikt in Single Page Applications ( SPA 's). Zonder hrefattribuut wordt de link niet goed blootgesteld aan ondersteunende technologie. Een voorbeeld hiervan is een link die een onclickgebeurtenis gebruikt in plaats van een hrefattribuut.

- [x] Zorg ervoor dat links herkenbaar zijn als links.

- [x] Zorg ervoor dat de controles statussen hebben :focus.

- [x] Gebruik het buttonelement voor knoppen.

- [x] Zorg voor een skip-link en zorg ervoor dat deze zichtbaar is wanneer de focus ligt.

- [x] Identificeer links die in een nieuw tabblad of venster worden geopend.

### Tafels

- [x] Gebruik het tableelement om tabelgegevens te beschrijven.

In de about us page wordt er gebruikt gemaakt van rijen en kolommen alleen wordt hiervoor geen table toegepast.

- [x] Gebruik het thelement voor tabelkoppen (met de juiste scopeattributen).

- [x] Gebruik het captionelement om een ​​titel voor de tabel op te geven.

### Forms

- [ ] **Alle invoer in een formulier is gekoppeld aan een overeenkomstig labelelement.**

Ze maken bij hun inputs geen gebruik van labels maar paragraven.

- [ ] **Gebruik fieldseten legendelementen waar nodig.**

Ze maken geen gebruik van fieldset en legend.

Bevat uw formulier meerdere secties met gerelateerde invoer? Gebruik dit fieldsetom ze te groeperen en legendom een ​​label te geven voor waar deze sectie voor is.

- [x] Ingangen gebruiken autocompletewaar nodig.

- [ ] **Zorg ervoor dat formulierinvoerfouten na indiening in de lijst boven het formulier worden weergegeven.**

Als ik een input niet invul en op submit klikt komt er geen formulierinvoerfouten te zien.

- [ ] **Koppel invoerfoutmeldingen aan de invoer waarmee deze correspondeert.**

- [ ] **Zorg ervoor dat fout-, waarschuwings- en successtatussen niet visueel worden gecommuniceerd door alleen maar kleur.**

### Media

- [ ] **Zorg ervoor dat media niet automatisch worden afgespeeld.**

De website bevat een filmpje die automatisch afspeelt. Dit kan blijkbaar afleidend en storend te zijn, vooral bij bepaalde soorten cognitieve beperkingen, zoals ADHD.

Om dit op te lossen kan ik een play en pauze button maken. `

- [x] Zorg ervoor dat mediabedieningen de juiste opmaak gebruiken.

- [ ] **Controleer of alle media kunnen worden gepauzeerd.**

Ik moet een pauze button maken die je kan activeren met de space button.

### Video

- [x] Bevestig de aanwezigheid van bijschriften.

- [x] Verwijder epileptische triggers.

### Audio

- [x] Bevestig dat transcripties beschikbaar zijn.

### Appearance

- [x] Controleer uw inhoud in gespecialiseerde browsermodi.

- [ ] **Vergroot de tekstgrootte naar 200%.**

De tekst lapt over naar elkaar zodra je het scherm vergroot naar 200%

- [x] Controleer nogmaals of de inhoud goed op elkaar aansluit.
 
- [x] Zorg ervoor dat kleur niet de enige manier is waarop informatie wordt overgebracht.

- [x] Zorg ervoor dat instructies niet alleen visueel of alleen audio zijn.

- [x] Gebruik een eenvoudige, duidelijke en consistente lay-out.

### Animation

- [x] Zorg ervoor dat animaties subtiel zijn en niet te veel flitsen.

- [x] Zorg voor een mechanisme om achtergrondvideo te pauzeren.

- [x] Zorg ervoor dat alle animaties voldoen aan de prefers-reduced-motionmediaquery.

### Color contrast

- [ ] **Controleer het contrast voor alle tekst van normaal formaat.**

Link documentatie: https://github.com/Davidvboxt/INK-Stage/wiki/Testen#kleuren-contrast

- [ ] **Controleer het contrast voor alle grote tekst.**
 
Link documentatie: https://github.com/Davidvboxt/INK-Stage/wiki/Testen#kleuren-contrast

- [ ] **Controleer het contrast voor alle pictogrammen.**

Link documentatie: https://github.com/Davidvboxt/INK-Stage/wiki/Testen#kleuren-contrast

- [x] Controleer het contrast van de randen van invoerelementen (tekstinvoer, keuzerondjes, selectievakjes, enz.).

- [x] Controleer tekst die afbeeldingen of video overlapt.

- [x] Controleer aangepaste ::selectionkleuren.

### Mobile and touch

- [x] Controleer of de site in elke richting kan worden gedraaid.

- [x] Horizontaal scrollen verwijderen.

- [x] Zorg ervoor dat knop- en linkpictogrammen gemakkelijk kunnen worden geactiveerd.

- [x] Zorg voor voldoende ruimte tussen interactieve items om een ​​scrollgebied te creëren.
