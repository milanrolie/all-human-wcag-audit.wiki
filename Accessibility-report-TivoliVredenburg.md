<img width="1440" alt="image" src="https://user-images.githubusercontent.com/112857190/197975805-51aa9bd1-7b9b-46a1-831e-c38e27c04e0c.png">


# Tivoli Vredenburg
Tivoli Vredenburg is een poppodium in Utrecht. Hier zijn ze druk bezig met accessibility op locatie, met rolstoel liften en veel mogelijkheden voor mensen met een beperking. Hierdoor is het ook erg belangrijk dat de website volledig accesable is. Hiervoor heb ik een rapport geschreven voor de website, die is te vinden in deze wiki.

Hier kun je de website bezoeken: www.tivolivredenburg.nl

## Lighthouse report

### Alt attributes

Image elements do not have [alt] attributes Deze error komt veel voor op de website, hierdoor is het met een screen reader erg moeilijk om te navigeren door de website. Deze error is wel makkelijk op te lossen. Door de regel `<img src="img_girl.jpg" alt="Girl in a jacket">` kun je beschrijven wat er wordt voorgelezen als mensen een screen reader gebruiken of als de afbeelding door omstandigheden niet geladen kan worden.
Al heb je een afbeelding op de achtergrond staan die geen toegevoegde waarde heeft voor mensen met een screen reader kun je in de alt tekst een spatie toevoegen. Hierdoor wordt er niets voorgelezen.

### Links

"Links do not have a discernible name" Deze error komt op de website ook veel voor. Dit is eigenlijk een vervolg op het vorige punt van de Alt tekst. Hierbij is alleen het probleem dat met een screen reader niet wordt voorgelezen waar de link heen gaat.

<img width="674" alt="image" src="https://user-images.githubusercontent.com/112857190/197980329-68a55b51-e85d-42ff-985b-baa1c5ebcff1.png">

Ook deze error is simpel op te lossen door middel van een alt attribute.

### Contrast

Contrast ratio is belangrijk voor een website. Veel mensen hebben last van slechtziendheid of kleurenblind. Hierdoor is het een must om genoeg contrast te hebben op de website. Tivoli maakt gebruik van de kleuren grijs op wit, voor mensen die slechtziend zijn is dit moeilijk te lezen. Hieronder een voorbeeld vanuit de Tivoli website:

<img width="320" alt="image" src="https://user-images.githubusercontent.com/112857190/197980805-060b6bc8-ded5-4d39-8f38-7fc4664a153f.png">

Dit probleem is op te lossen door het contrast te vergroten. Er zijn meerdere tools waarmee je het contrast kunt controleren, deze tools kun je gebruiken bij het opzetten van een website.

### Heading elements

"Heading elements are not in a sequentially-descending order" Deze error betekend dat de volgorde van Headings niet klopt op de pagina. In veel gevallen is de staat boven in de pagina heading 2, alles wat daaronder staat zal andere heading namen moeten hebben oplopend naar 6. Deze structuur is belangrijk om consistent in de website te zetten zodat het navigeren makkelijk wordt gemaakt.

### Interactive elements

De buttons en links op de website van Tivoli zijn wel te onderscheiden van de rest van de content, het enige probleem is dat de rest van de content überhaupt niet wordt weergegeven als je er doorheen gaat met tab of een screen reader. Dit is op te lossen door alle elementen de juiste benaming te geven en je HTML semantisch op te bouwen.

### Keyboard

Met een keyboard door de website gaan kan, maar is niet optimaal. De eerste 5 tabs die je indrukt geven niets weer. Daarna kom je gelijk bij het menu, dit vind ik erg goed. Het probleem met het menu is wel dat deze niet automatisch opent, maar wel door alle links binnen het menu gaat. Dit betekend dat je op iedere pagina eerst het volledige menu door moet gaan als je naar de pagina wilt. 

### Headings and landmarks

Tivoli heeft hun website netjes opgebouwd. Alle onderdelen in de website zijn netjes vernoemd.

### Manual check

Niet alles kan gecheckt worden door de Lighthouse tool. Lighthouse heeft een kopje waarbij zij dingen aankaarten waar handmatig even naar gekeken moet worden. Hierdoor kun je aan de hand van de lijst de website checken op volledige accesebility.

#### Taborder

De taborder van Tivoli is niet ideaal. Wat mij het meest stoort is dat als je met tab door de website gaat je als tweede onderwerp de "footer social elements" krijgt. Om op te zoeken welke concerten er zijn en tickets te kopen is dit geen prioriteit.

Ook kun je netjes door de komende evenementen tabben en gelijk naar de links tickets kopen gaan. Echter als een concert uitverkocht is wordt dat niet meegenomen in de tab order waardoor je nooit kunt weten of een concert uitverkocht is of niet.


<img width="1440" alt="image" src="https://user-images.githubusercontent.com/112857190/197985119-06e830d8-9f61-4ba3-9d17-3a1cff0a6cce.png">

## A11y

Dit is een checklist die je kunt gebruiken om handmatig een website te checken op accesebility. Hieronder staan alle problemen die ik tegen ben gekomen met het doorgaan van de checklist op de website van TivoliVredenburg.

### HTML Validation
De HTML van de website geeft onwijs veel errors 

<img width="106" alt="image" src="https://user-images.githubusercontent.com/112857190/197986610-7959c1e3-d9f6-4bb4-b244-8c1163220856.png">

Hier moet absoluut naar gekeken worden. Ik denk dat een grootste probleem ligt bij het maken van de website in Wordpress. Ik denk dat doordat er veel plugins gebruik worden de errors blijven opstapelen omdat alle plugins anders met de website communiceren.

### Alt atributes

Alt atributes kloppen net als bij de check van Lighthouse hier ook niet, veel elementen op de website doen het wel goed maar er zijn er ook een aantal die nog niet kloppen

### Headings

De titels zijn niet goed opgebouwd op de website, ze staan niet op chronologische volgorde van de website. Echter is dit wel erg gemakkelijk om aan te passen. 

### Buttons

Wat de buttons betreft vind ik het een ingewikkeld probleem. De button (hieronder te zien) heeft niet het uiterlijk van een button.

<img width="220" alt="image" src="https://user-images.githubusercontent.com/112857190/198003499-72653407-d8b0-4c65-b403-ca5ba12ea638.png">

Nu word de tag `a` gebruikt om de link te creëren, maar ik denk dat het misschien beter om de links als buttons te coderen.


## Screen reader test

De website van Tivoli is niet geschikt voor screen readers. Veel elementen worden opgenoemd met verkeerde namen, er is niets van te begrijpen. Dit is een groot gemis voor de website, ik denk dat het heel belangrijk is voor een bedrijf waarin geluid en muziek centraal staat de website ook toegankelijk is voor mensen waarbij geluid het enige is waarmee ze de website kunnen gebruiken. Ik raad Tivoli aan om hier goed naar te kijken en aandacht aan te besteden. 

Door namen van elementen juist op te bouwen kunnen ze voorkomen dat de screen reader dingen dubbel benoemd. 
Teksten die op de pagina worden niet benoemd door de reader. Alle knoppen worden wel benoemd, maar het is niet duidelijk waar de knop op slaat.


## Conclusie

De toegankelijkheid van de website is redelijk goed, er zijn een aantal dingen wat wel echt verbeterd kan worden. De website is doormiddel van tab prima te bedienen maar het kan beter. De screenreader is wel een aandachtspunt. Ook hierbij geldt dat het wel mogelijk is om de site te bezoeken maar het is absoluut niet gebruiksvriendelijk en toegankelijk. Ik denk dat in de huidige maatschappij Tivoli enorm veel baad heeft bij het toegankelijker maken van hun website. 

