# Wiki Rens Koster
## Week 3
Eerst hadden we wat ideeën gegenereerd d.m.v. een mindmap, waar we vervolgens het idee van een cocktailfinder uit haalden.

vervolgens hebben we verschillende producteisen opgesteld die in onze site moeten zitten, zoals de mogelijkheid voor gebruikers om een account aan te maken en in te loggen, cocktails te zoeken op basis van ingrediënten en voorkeuren, en resultaten te filteren of sorteren. Daarnaast moet de site een speelse, tropische uitstraling hebben die past bij de doelgroep en eenvoudig in gebruik zijn.

Deze week heb ik me verdiept in hoe we de zoekfunctie intuïtief kunnen maken, hoe we filters en voorkeuren duidelijk kunnen weergeven en hoe de visuele stijl bijdraagt aan de gebruikerservaring. Ik heb gekeken naar de beste manier om interactie-elementen zoals zoekbalken en filters logisch en toegankelijk te maken.

Voor het filteren van producten leek het mij het handigste om de gebruiker een soort vragenlijst te geven met de ingrediënten, en zo lopen ze door het proces heen. Ook zouden ze handmatig ingrediënten kunnen invullen, als ze deze stappen niet willen doorlopen. Filters moeten makkelijk aanpasbaar zijn en de vormgeving moet helder en uitnodigend blijven. Voor de look en feel kunnen we werken met een tropisch kleurenpalet en speelse typografie om de juiste sfeer te creëren. 

### Na feedback
Bij het feedback gesprek kregen wij te horen dat ons huidige concept nog niet een feature heeft waardoor een klant naar onze site zou kunnen gaan, i.p.v. het vragen aan bijvoorbeeld ChatGPT. We hebben daarom besloten om allemaal zelf een paar lo-fi schermen te maken van onze site en het idee wat wij erbij hebben, met nieuwe features

## Lo-fi schermen
![IMG_0036](https://github.com/user-attachments/assets/c9bfa9a1-4dad-4ce9-a12b-0ab2ab598ff4)
In mijn Lo-fi schermen heb ik de volgende features verwerkt:
- **Een section met de populairste cocktails** - Dit kan op basis van likes of reviews zijn en hier kan een gebruiker de hoogst beoordeelde cocktails zien. Vervolgens kan de gebruiker de soort alchohol aanklikken om zo de cocktails te zien op basis van zijn alchohol keuze.
- **Profielvoorkeuren** - een gebruiker kan op basis van een soort quiz zijn voorkeuren in drankjes door geven. Hij kan informatie doorgeven zoals zijn favoriete soort alchohol etc. De site zal dit dan onthouden en voor altijd opties filteren op basis van zijn voorkeuren.
- **Cocktaillijst** - Ook is er een lijst beschikbaar met elke cocktail die de API biedt. Deze wordt al standaard gefilterd op basis van de voorkeuren, maar de gebruiker kan dan ook deze lijst sorteren op de gewenste volgorde.

## Week 4
Deze week hebben wij getest en geëxperimenteerd met verschillende features die wij in de site willen verwerken. Dit hebben we op basis van wat interviews gedaan en wat reeel was voor ons. Ik heb deze interviews afgelegd met wat vrienden, die een interesse hebben in het maken van cocktails, deze kan je zien in de main wiki page.

Door middel van deze interviews hebben wij de belangen van de gebruiker nog beter in kaart kunnen brengen. Zo hebben we geprobeerd om alles zo overzichtelijk mogelijk te houden, een optie om cocktails op te slaan erin te verwerken en een random cocktail knop zodat de gebruiker verrast kan worden. We hopen natuurlijk de site verder te valideren d.m.v. een prototype, zodat we weten dat de features die wij maken niet uiteindelijk toch overbodig zijn

Nadat wij een besluit hebben gemaakt wat wij wilden verwerken, hebben we taken verdeeld over waar wij research over gaan doen en e.v.het een begin te maken hieraan. Ik heb hierbij het coderen met gebruik van EJS gekozen, aangezien ik dit waarschijnlijk veel ga gebruiken. Bij onze site willen we onderaan de page een hele lijst met alle cocktails hebben, en aangezien onze database veel cocktails heeft, gaat het veel moeite kosten om elke individueel erin te coderen. Ook is het niet handig als er nieuwe cocktails worden toegevoegd. Daarom gaan we gebruik maken van een forEach loop. Dit zal er zo uitzien: 


<img width="400" alt="Screenshot 2025-03-06 at 16 09 01" src="https://github.com/user-attachments/assets/46f322dc-4834-4f8a-82b0-da44e399227e" />

Bij het maken van de home page had ik nog moeite met het bedenken van hoe wij het deel deden voor de meest populaire cocktails en voor de cocktails made by users. Misschien dat dat kwam omdat de server zelf nog niet opgesteld was voordat ik hieraan begon, ik had immers geen data die ik erin kon zetten om te verwerken. Ik denk dat meer mogelijk is, wanneer dit wel gedaan is. Daarom denk ik dat wij volgende week meer progressie kunnen maken, ook hierin.

### Vragen voor feedback sessie
- Wat is de juiste manier om te beginnen, waar moeten we mee beginnen bij het coderen?
- Hebben wij goed genoeg beargumenteerd waarom wij elke feature in de app verwerken?
- Zijn er dingen in ons concept van de site, die heel lastig of niet reëel zouden kunnen zijn met uitwerken?

## Week 5
Deze week heb ik nog definitieve stippen op de styling gezet, zoals het checken bij de doelgroep en een besluit maken over het lettertype. De afwegingen die wij hebben gedaan bij het lettertype staan in de algemene wiki. 

Daarnaast heb ik ervoor gezorgd dat de views correct gelinkt werden met de desbetreffende ejs pagina. Dit ging goed voor de pagina's naast de pagina's die informatie van de API gebruikten. Na het opzoeken, kwam ik erachter dat ik was vergeten om bij app.get de API nog niet eens had aangesproken. Door dit toe te voegen laadde de pagina correct. Voor nu heb ik bij deze pagina wat simpele css toegevoegd zodat het er wat cleaner uitzag.

Ook heb ik ervoor gezorgd dat mensen hun eigen recepten kunnen uploaden m.g.v. multer, zodat ze ook fotos kunnen toevoegen. Dit process ging best soepel, omdat ik een goeie site had gevonden die het stap voor stap [uitlegde](https://medium.com/swlh/how-to-upload-image-using-multer-in-node-js-f3aeffb90657). Het is nog niet helemaal perfect, want de labels die ik heb gebruikt voor het form sluiten nog niet aan op ons gewenste eindresultaat. Ook wil ik nog dat wanneer een gebruiker een recept heeft geüpload, dat hij wordt geredirect naar alle geüploade recepten. Heb alleen nog geen tijd gehad om dit te configureren. 

### vragen feedback
- apart user cocktail scherm
- hoe het usercocktail schema
- cocktail matching op basis van opgeslagen

## Week 6
Ik heb ervoor gezorgd dat zowel API-cocktails als cocktails uit de database correct worden weergegeven op de instructiepagina. Dit was nog best een gedoe, het lukte mij om of de API cocktails te laten laden OF de database cocktails. Ik had een functie die, naar mijn mening, had moeten werken, maar hij bleef bij de database cocktails aangeven dat hij de cocktail niet kon vinden. De uiteindelijke oplossing hiervoor, was om bij het cocktailschema aan te geven in welke collection ze terecht kwamen. Nadat ik dat had toegevoegd laadden ze bijna volledig in, maar ik was nog niet klaar omdat de afbeeldingen van nieuw geüploade cocktails niet wilden laden. Uiteindelijk bleek dat het pad naar de afbeeldingen verkeerd werd opgeslagen in de database. Door dit te corrigeren en ervoor te zorgen dat ze op de juiste manier werden opgehaald, is dit probleem gefixt.

Ook heb ik op basis van het nieuwe cocktailschema dat wij hebben gemaakt de upload pagina gestyled. Ik wilde toevoegen dat wanneer de gebruiker een afbeelding uploadde hij/zij deze afbeelding als preview kon zien. Ik wilde de uploadknop er als een grote vierkante knop laten uitzien die ook verdwijnt zodra een afbeelding is geüpload. Dit bleek eerst niet goed te werken omdat de knop niet wegging na het uploaden, maar door JavaScript toe te voegen die de knop verbergt na het selecteren van een afbeelding, werkte het wel. Ook zorgt deze javascript ervoor dat hij de preview toont van de afbeelding

Daarnaast heb ik een "Surprise Me!" knop toegevoegd op de homepage. Deze kiest willekeurig een cocktail uit de database of API en stuurt de gebruiker naar de instructiepagina. Ik vond het lastig om de code te bedenken die ervoor zorgt dat hij of uit de database of uit de API  een cocktail kiest. Heb uiteindelijk een if gebruikt die een 1/10 kans heeft om iets uit de database te halen, anders kiest hij een cocktail uit de API. Toen ik deze feature toevoegde, kreeg ik ineens een error bij elke instructiepagina. Na wat debuggen kwam ik erachter dat de server crashte door een fout in de nieuwe route. Dit heb ik opgelost door de route goed te structureren en te checken of de juiste data werd meegegeven aan het ejs file.

### vragen feedback
-In welke mate uitleggen wat je heb gedaan wiki/persoonlijke wiki
-Waarom linkt javascript niet met deze pagina

## Week 7
Deze week heb ik bij de profielpagina ervoor gezorgd dat gebruikersgegevens correct worden weergegeven, zoals hun gebruikersnaam en zelf gemaakte cocktails. Om eigen gemaakte cocktails op de profielpagina te laten zien, heb ik in de /profile route een variabele toegevoegd die alle cocktails ophaalt die door de ingelogde gebruiker zijn gemaakt:
<img width="583" alt="Screenshot 2025-03-31 at 11 34 14" src="https://github.com/user-attachments/assets/4570ca44-3db7-4ec5-922b-44efebda2011" />. 

Deze kan dan vervolgens gerendeerd worden op de ejs page. Wij willen eigenlijk ook dat ze hun profiel kunnen aanpassen, inclusief hun gebruikersnaam, e-mail en profielfoto. Dit moet nog verder worden uitgewerkt.

Verder heb ik veel gewerkt aan de algemene styling van de site; ik heb een stijlblad gemaakt (te zien in gezamenlijke wiki), reviews gestyled, een logo gemaakt, styling voor inloggen en registreren, detail pagina's, en het filter.

Bij het filter heb ik ook nog bepaalde javascript toegevoegd, zodat het een knop is waar de gebruiker op kan klikken en over de resultaten heen kan gaan. De javascript die ik heb toegepast hiervoor is vergelijkbaar met de code voor een hamburger menu, waar je een class toevoegt als je op de knop klikt, waardoor hij in beeld komt. 

Uit de test met klasgenoten kregen wij te horen dat bij het uploaden van een cocktail het nog niet helemaal duidelijk was wat ze precies moesten invullen waar en wat welke knop precies deed. Er was best veel verwarring op dit gebied. Daarom heb ik de layout van de invul vlakken aangepast. Ik denk dat er nu meer logica inzit, qua placement van de tekst fields. Ik zou dit graag nog een keer testen om te kijken of dit werkt. Ook heb ik de remove ingredient knop aangepast naar een kruisje naast het desbetreffende ingredient. Ik heb javascript hierbij gemaakt die de dichtstbijzijnde class '.ingredient-row' weghaalt, hierdoor verwijdert hij het goeie ingredient en niet gewoon de laatste.

Ook heb ik geprobeerd om de flash messages in te stellen, maar heb hier nogsteeds moeite mee. Wij willen dat wanneer een gebruiker een fout maakt bij het inloggen of registreren, dat hij een message krijgt die hem hierop wijst. Het is gelukt om een melding te krijgen wanneer een gebruiker een feature wilt gebruiken waarvoor hij of zij ingelogd moet zijn. Dit heb ik gedaan door een isAuthenticated function the maken. 
<img width="534" alt="Screenshot 2025-03-31 at 11 49 19" src="https://github.com/user-attachments/assets/13054584-3700-4931-9508-baa1c95af692" />

Deze checkt of de gebruiker is ingelogd en als dat niet zo is redirect hij de user naar de login page. isAuthenticated heb ik vervolgens toegevoegd aan bepaalde app.get en app.posts. Maar het lukt mij dus niet om de message te displayen als het wachtwoord of login gegevens verkeerd zijn, het wordt wel aangegeven in de terminal, maar het word gewoon niet getoond op de page zelf.

### Feedback vragen
- Hoe kan ik deze messages wel Laten werken

## Week 8
Deze week heb ik vooral gefocused op bepaalde bestaande functies die we hebben en die te verbeteren. Mariska heeft ervoor gezorgd API cocktails ook reviewed kunnen worden, en daarom heb ik de top cocktails geüpdatet zodat zij ook deze nieuwe API cocktails bevatten. Dit doe ik door eerst de top 5 uit de API te halen en daarna de top 5 uit de uploaded, allebei uit de database. Deze combine ik vervolgens tot een array, die ze weer op de goeie manier sort en ze sliced weer tot 5 cocktails die displayed kunnen worden. Zo ziet de code eruit: 

    const combinedTopCocktails = [...dbTopCocktails, ...apiTopCocktails]
      .sort((a, b) => b.averageRating - a.averageRating)
      .slice(0, 5);

Ook heb ik wat errors gefixt bij het raten, zo gingen de sterren in reverse order, de 1e ster was 5 en de 5e was 1. Heb eerst dit geprobeerd op te lossen door in de ejs file de order voor de buttons aan te passen, maar hierdoor ging er iets fout in de css. Uiteindelijk heb ik dit opgelost door direction: rtl toe te voegen. dit reversed de direction van de html en hierdoor bleek het te werken.

Ook heb ik de styling van het favorieten aangepast; het heeft nu een cleanere look en toggled goed als je de cocktail wilt opslaan. Ook heb ik in het laden van de route een aanpassing gemaakt dat hij eerst kijkt of de gebruiker is ingelogd, als dit zo is kijkt hij of hij door de gebruiker gefavorite is, en als dit het geval is voegt hij de class toe zodat het hartje gevuld blijft als de cocktail opgeslagen is.

Vervolgens heb ik nog met linters geprobeerd de css schoner the maken. Ik heb bijna elke error opgelost, behalve errors over camelCasing omdat wij geen tijd meer hadden om al deze benamingen consistent te maken. Ook heb ik prettier geïnstalleerd en deze toegepast op de css.
