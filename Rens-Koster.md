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
### vragen feedback
-In welke mate uitleggen wat je heb gedaan wiki/persoonlijke wiki