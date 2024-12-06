# WCAG AUDIT op de drop & heal website 

Ik heb een nieuwe versie gemaakt van mijn Drop & Heal-website en die gaan wij testen. In mijn onderzoek gaan we erachter komen of mensen met een tijdelijke of permanente beperking de website net zo goed kunnen gebruiken als mensen zonder beperking. Dit ga ik doen door middel van het uitvoeren van een lighthouse test en handmatige test. 

##  lighthouse test 

ik heb in totaal 4 webpaginas gemaakt die ik door de lighthouse test gehaald gaan worden.

hieronder staan de scores van de lighthouse test op iedere pagina 
- homepage [82% toegankelijk](https://ibb.co/ZJnwBb3)
- introductie page [92% Toegankelijk](https://ibb.co/hKYw25h)
- algemene informatie page [79% toegankelijk](https://ibb.co/X7GN9vF)
- rouwtaken page  [82% toegankelijk](https://ibb.co/Zm4k2kq)
- account page [79% toegankelijk](https://ibb.co/Gd9dmt7)

de 3 problemen die naar boven kwamen waren 

### Probleem met de a oftewel link in de knop
Het gebruik van een a binnen een knop kan verwarrend zijn voor gebruikers, vooral voor degenen die schermlezers gebruiken. Schermlezers kunnen de knop en de link als hetzelfde beschouwen, wat leidt tot verwarring over welke actie er uitgevoerd moet worden. vooral als er meerdere links gebruikt worden in de pagina daarom is een scheiding hiervan belangerijk.

Wat heeft de gebruiker eraan?
Door dit probleem op te lossen en knoppen en links duidelijk van elkaar te scheiden, weten gebruikers precies welke actie ze moeten uitvoeren. Dit maakt de website gebruiksvriendelijker voor iedereen, vooral voor mensen met een visuele beperking.

### Taalattribuut ontbreekt
Het taalattribuut (lang) ontbreekt in het HTML-document. Dit betekent dat schermlezers niet weten in welke taal de tekst op de pagina is geschreven, wat de leesbaarheid voor gebruikers die afhankelijk zijn van schermlezers kan belemmeren.

Wat heeft de gebruiker eraan?
Wanneer het taalattribuut wordt toegevoegd, kan de schermlezer de tekst correct voorlezen in de juiste taal. Dit zorgt ervoor dat gebruikers die moeite hebben met lezen of visuele beperkingen, de inhoud van de website correct kunnen begrijpen.

### Onvoldoende duidelijke labels bij formulieren
Sommige formulieren op de website missen duidelijke labels. Dit is een probleem voor gebruikers van schermlezers, omdat ze niet weten wat ze in de invoervelden moeten invullen.

Wat heeft de gebruiker eraan?
Het toevoegen van duidelijke labels zorgt ervoor dat gebruikers, vooral die met visuele beperkingen, makkelijk kunnen begrijpen welke informatie ze in een formulier moeten invullen. Dit verbetert de gebruikerservaring en maakt de website toegankelijke

## handmatige test
naast een lighthouse test heb ik ook een handmatige test gedaan.


### Screenreader Test:

Tijdens mijn screenreader-test kwam ik erachter dat de screenreader soms onnodige informatie herhaalt. Bijvoorbeeld, wanneer er een "banner" op de pagina is, noemt de screenreader dit herhaaldelijk. Ook wanneer een `<span>` wordt gebruikt, leest de screenreader de tekst dubbel voor. Dit is verwarrend voor gebruikers omdat ze niet weten of ze hetzelfde al hebben gehoord of dat er iets nieuws is. Daarnaast werd er twee keer een beschrijving van een knop gelezen: de eerste keer voor de knop zelf en de tweede keer voor de link binnen de knop, wat dus dubbel was.

Waarom dit storend kan zijn: Dit maakt het moeilijk voor gebruikers die een screenreader gebruiken om te begrijpen welke elementen op de pagina belangrijk zijn, omdat ze onnodige herhalingen horen.
Oplossing: Door de herhalingen in de code te verwijderen en ervoor te zorgen dat links en knoppen duidelijk gescheiden zijn, wordt de gebruikerservaring verbeterd. in dit geval de a in de button

### Keyboard Test:

Bij de toetsenbordtest ontdekte ik dat de pagina niet goed reageerde op toetsenbordnavigatie. De focus-indicatoren (de markeringen die aangeven welk element je geselecteerd hebt) ontbreken voor knoppen en links, wat ervoor zorgt dat de gebruiker niet weet welk element actief is.

Waarom dit storend kan zijn: Gebruikers die geen muis kunnen gebruiken (bijvoorbeeld mensen met een fysieke beperking) moeten de website via het toetsenbord kunnen navigeren. Zonder duidelijke focus-indicatoren weten ze niet welk element ze selecteren.
Oplossing: Het toevoegen van zichtbare focus-indicatoren voor alle interactieve elementen zoals knoppen en links is essentieel. Dit helpt toetsenbordgebruikers om de juiste elementen te vinden en ermee te interageren.

### A11y Checklist:

Tijdens de toegankelijkheidstest kwam ik een aantal andere belangrijke verbeterpunten tegen:

Button Grootte voor Slechtzienden: De knoppen op de website zijn te klein, wat problematisch is voor gebruikers die slechtziend zijn en moeite hebben met het klikken op kleine elementen.

Waarom dit storend kan zijn: Kleine knoppen zijn moeilijk te klikken voor mensen met een visuele beperking of motorische beperkingen.
Oplossing: Het vergroten van de knoppen zorgt ervoor dat ze gemakkelijker te selecteren zijn voor deze gebruikers.






