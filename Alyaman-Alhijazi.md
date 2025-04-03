# Week3

## orienteren en begrijpen:
In deze week heb ik me verdiept in verschillende technische en visuele aspecten van ons product.
Als eerste heb ik een technische analyse gedaan, hierbij heb ik gekeken naar:
1. eisen vanuit de opdracht.
2. technische oplossingen voor zowel de backend als de frontend.
3. interactie met de gebruiker en hoe dit zou kunnen werken in de backend.
4. de structuur van ons project (mapjes, bestanden, routes en server).
5. welke Api geschikt zou zijn voor wat wij willen bereiken met ons app.
6. hoe je API-data ophaalt met express en fetch.

daarnaast heb ik de basis structuur van ons project en repo aangemaakt in git.

## verbeelden en conceptualiseren:
Bij het ontwerpen van de zoek- en filterfunctie heb ik rekening gehouden met de belangen van de eindgebruiker. 
Onze doelgroep wil snel en eenvoudig cocktails vinden die aansluiten bij hun beschikbare ingrediënten en stemming. 
Daarom hebben we gekozen voor:

1. Een intuïtieve zoekbalk waarin gebruikers hun ingrediënten kunnen invoeren.
2. Filteropties op basis van 'vibes' zoals feestelijk, ontspannend of zomers,
   zodat de resultaten beter aansluiten bij de gebruikerservaring.
3. Duidelijke visuele feedback door middel van een overzichtelijke weergave van resultaten,
   inclusief afbeeldingen en ingrediëntenlijsten.
## feedback:
ons feedback was dat wij naar manieren of features moeten kijken dat ons app bijzonder of aantrekkelijk
om te gebruiken maken.
daarna meerdere lof schermen maken en beslissen een eindversie maken met de belangrijkste features voor de gebruiker.

## conclusie:
deze week heb ik me voornamelijk bezig gehouden met de backend van ons project, door onderzoek te doen naar 
benodigde technieken en mogelijkheden voor de interacties in ons website.
daarnaast heb ik zelf studie gedaan naar onderwerpen die wij in de les hebben behandeld, omdat niet alles 
helder was voor mijn zoals dat nam maar een [ackage manager is en geen framework.

# week 4
in deze week heb ik me bezig gehouden met het verwerken van de feedback van vorig week, strevend naar een concept 
die alle gebruikersbelangen waar maakt.

## mijn concept:

**1.🔎 Zoeken op ingrediënten of cocktailnaam**
* Gebruikers kunnen een lijst met beschikbare ingrediënten invoeren.
  De app toont alle cocktails die met deze ingrediënten gemaakt kunnen worden.
* Ook is er een zoekfunctie op naam, zodat gebruikers een specifieke cocktail kunnen opzoeken.

**2. 🔄 Filteropties (Licht, Sterk, Seizoensgebonden)**
* Gebruikers kunnen drankjes filteren op sterkte (lichte of sterke cocktails).
* Cocktails worden ingedeeld op basis van seizoenen (zomerse, winterse, etc.).
  Dit maakt het makkelijker om een cocktail te vinden die bij de situatie past.

**3. 🏆 Cocktail Leaderboard (Top-rated Cocktails)**
* De populairste cocktails worden weergegeven op een leaderboard.
  Dit kan gebaseerd zijn op de CocktailDB API.
* Gebruikers kunnen ontdekken welke cocktails wereldwijd het meest geliefd zijn.

**4. 🎲 Cocktail Roulette (Verrassingssuggestie)**
* Een knop waarmee gebruikers willekeurig een cocktail kunnen laten genereren.
  Handig voor als iemand niet weet wat te kiezen of iets nieuws wil proberen.
  Gebruikt de "Random Cocktail" endpoint van de API.

**5. Gebruikers kunnen eten cocktail uploaden**
* Gebruikers vullen een formulier in met de naam, ingrediënten, bereidingswijze en eventueel een afbeelding.
* Met de backend slaan we deze op in ons MongoDB database.
* Deze dat wordt weer opgehaald en weergegeven in de app.

**6. Beoordeling en rating**
* Elke cocktail krijgt een reviewsysteem waarbij gebruikers een rating (1-5 sterren) en een comment kunnen achterlaten.
* Deze reviews worden opgeslagen in de database en bij de betreffende cocktail weergegeven.
* Wij kunnen een gemiddelde rating berekenen en tonen in het leaderboard.

**Hoe dat zou kunnen werken?**
1. eerst zoeken in de CocktailDB Api.
2. Als een cocktail daar n

iet staat dan zoeken in ons eigen database.
3. Beoordelingen en ratings worden opgeslagen in ons eigen database.

## Mijn vragen voor de docenten:
1. Hoe werkt het met fotos van de cocktail uploaden in een formulier?
* Met Multer
2. Is de beoordelingen en leaderboard haalbaar? 
* door de gemiddeld van de rating te berekenen
3. Kun je zelf een random cocktail suggestie bouwen of is het API afhankelijk?
* het si haalbaar met de huidige API

## Lo-Fi schermen
<img src="https://github.com/user-attachments/assets/ae6bb559-dcc7-4546-9730-3dd9680a4fa9" width="300">
<img src="https://github.com/user-attachments/assets/66e50169-6d66-48ca-9211-60cbd388e8a8" width="300">
<img src="https://github.com/user-attachments/assets/67d9d4b5-4f75-4079-aa3b-d5d0bc0b6487" width="300">
<img src="https://github.com/user-attachments/assets/fa8be1e7-1a1d-44f2-8217-0aa18077cd0d" width="300">

## Technische Analyse 2:
Onze app helpt gebruikers om cocktails te zoeken op basis van ingrediënten of naam, cocktails te beoordelen,
en een random cocktail te krijgen. Daarnaast kunnen gebruikers filters toepassen (zoals alcoholsoort en sterkte), 
en zelf recepten uploaden.

**Om dit te bouwen gebruiken we:**
1. Backend: Node.js + Express (voor de API
2. Database: MongoDB met Mongoose (voor het opslaan van cocktails en gebruikers)
3. Frontend: React en/of TailwindCSS (voor een snelle en moderne UI)
4. Externe API: TheCocktailDB (voor het ophalen van bestaande cocktails)
5. Authenticatie: JWT (voor veilige gebruikerslogins)
6. Beeldopslag: Multer (voor afbeeldingen van cocktails)

**Wat hebbenn wij nodig en hoe realiseren wij dat?**
### 1. 🔍 Zoekfunctie:
We willen dat gebruikers cocktails kunnen zoeken door een naam in te typen of een alcohol soort te selecteren.

**Oplossing:**
* Express backend met een route die cocktails uit MongoDB zoekt op naam of alcohol soort naam.
* MongoDB $regex wordt gebruikt om flexibel te zoeken op tekst.

**Backend (Express) route:** _Bron is: https://www.geeksforgeeks.org/mongodb-regex/_

app.get('/api/cocktails/search', async (req, res) => {
    const { name, ingredient } = req.query;
    let query = {};

    if (name) query.name = { $regex: name, $options: 'i' };
    if (ingredient) query.ingredients = { $regex: ingredient, $options: 'i' };

    const cocktails = await Cocktail.find(query);
    res.json(cocktails);
});

### 2. ⭐ Beoordelingssysteem (Sterren geven aan een cocktail)
Gebruikers kunnen een beoordeling (1-5 sterren) geven aan cocktails.

**Oplossing:**
* MongoDB array in cocktailschema waarin beoordelingen van gebruikers worden opgeslagen.
* Bij elke beoordeling wordt het gemiddelde opnieuw berekend.

**Backend route** _GPT_

app.post('/api/cocktails/rate', async (req, res) => {
    const { cocktailId, rating, userId } = req.body;

    const cocktail = await Cocktail.findById(cocktailId);
    cocktail.ratings.push({ userId, rating });

    // Gemiddelde opnieuw berekenen
    cocktail.avgRating = cocktail.ratings.reduce((sum, r) => sum + r.rating, 0) / cocktail.ratings.length;

    await cocktail.save();
    res.json(cocktail);
});

**Frontend route**
idk yet-----

### 3. Random cocktail button
De gebruiker kan een willekeurige cocktail laten genereren.

**Oplossing:**
* MongoDB gebruikt $sample om willekeurig een cocktail te kiezen.

**Backend route**

`app.get('/api/cocktails/random', async (req, res) => {`
    `const cocktail = await Cocktail.aggregate([{ $sample: { size: 1 } }]);`
    `res.json(cocktail);`
`})`

**Frontend knop**
idk yet----

### 4. 📝 Formulier om een recept te uploaden
Gebruikers kunnen hun eigen cocktail uploaden met een naam, ingrediënten, bereidingswijze en een afbeelding.

**Oplossing**
* Multer wordt gebruikt om afbeeldingen lokaal te bewaren.
* Cocktailgegevens worden opgeslagen in MongoDB.

**Backend route**
idk yet----

**Frontend**
idk yet----

### 5. filteren en sorteren
Filters
* Alcoholsoort
* Glas
* Mocktail of alcoholisch

Sorteren
* Op beoordeling
* Op sterkte

**Oplossing**
* MongoDB $match en $sort voor filtering en sorteren.

**Backend route**

`app.get('/api/cocktails', async (req, res) => {
    let query = {};
    if (req.query.alcohol) query.alcoholType = req.query.alcohol;
    if (req.query.glass) query.glassType = req.query.glass;
    if (req.query.mocktail) query.isAlcoholic = req.query.mocktail === 'false' ? false : true;

    let cocktails = await Cocktail.find(query);
    if (req.query.sort) cocktails = cocktails.sort((a, b) => b[req.query.sort] - a[req.query.sort]);

    res.json(cocktails);
});`

### Evaluatie van de technieken en oplossingen

| Functionaliteit                     | Oplossing         | Alternatief | Beoordeling |
|--------------------------------------|------------------|-------------|-------------|
| **Zoekfunctie (Cocktail op naam/alcoholsoort)** | MongoDB `$regex` voor flexibele zoekopdrachten | Full-text search | ✅ `$regex` is eenvoudig en effectief. |
| **Beoordelingssysteem (Sterren geven)** | MongoDB-array met ratings + gemiddeld berekenen | Externe review API (bv. Trustpilot) | ✅ Directe opslag in database is efficiënt. |
| **Random Cocktail Button** | MongoDB `$sample` om een willekeurige cocktail te kiezen | Genereren op basis van timestamp | ✅ `$sample` is eenvoudig. |
| **Recepten uploaden (met afbeelding)** | Multer voor lokale opslag of Cloudinary voor externe opslag | Amazon S3 | ✅ Cloudinary is schaalbaar en eenvoudig, maar vereist een API-key. dus gebruiken wij Multer |
| **Filters (op alcoholsoort, glas, sterkte)** | MongoDB `$match` + frontend filters | GraphQL met custom resolvers | ✅ MongoDB filtering is snel en eenvoudig te implementeren. |
| **Sorteren (op beoordeling, sterkte)** | MongoDB `$sort` | Idk yet---- | ✅ Backend sorting is efficiënter |
| **Authenticatie (gebruikersaccounts)** | JWT voor token-based authenticatie en bcyrpt voor hashing| OAuth (Google/Facebook login) | ✅ JWT is eenvoudig en veilig. |
| **Cocktails opslaan (favorietenlijst)** | MongoDB-relatie tussen users en cocktails | idk yet----| ✅ MongoDB-opslag is persistent, maar vereist databasebeheer. |

## to do voor in de weekend
1. Basis setup
> MongoDB database aanmaken
> data base link toevoegen aan de .env bestand
> express server opzetten

2. database modellen maken voor gebruikers en cocktails
> een map /models aanmaken
> een Cocktail model (models/Cocktail.js) aanmaken
> een Gebruiker model (models/User.js) aanmaken

3. Routes aanmaken voor cocktails en gebruikers
> een Cocktail route toevoegen (routes/cocktailRoutes.js)
> een Gebruiker route toevoegen (routes/userRoutes.js)
> de routes toevoegen aan server.js

4. Authentication en User Registratie toevoegen
> bcrypt en jsonwebtoken installeren voor beveiliging:
> registratie in routes/userRoutes.js implementeren
> login in routes/userRoutes.js implementeren

5. Feedback? 


# Week 5
De afgelopen week heb ik gewerkt aan het ontwikkelen van de gebruikersauthenticatie voor onze CocktailFinder-applicatie. Dit omvatte de registratie, inloggen en uitloggen van gebruikers met een goed doordachte sessiehandling.

## Prototypen
### Functionaliteiten die ik heb ontwikkeld:
* ✔ Registratie: Gebruikers kunnen een account aanmaken en worden automatisch doorgestuurd naar de loginpagina.
* ✔ Inloggen: Geverifieerde gebruikers kunnen inloggen en krijgen toegang tot hun profiel.
* ✔ Sessiebeheer: Na succesvolle login wordt een sessie aangemaakt om de gebruiker ingelogd te houden.
* ✔ ❌ Uitloggen: Gebruikers kunnen hun sessie beëindigen met een logout-knop.
* ✔ Error-handling: Feedbackberichten voor incorrecte invoer en serverfouten.

### verdiepingen in technologieën en methoden:
Tijdens de ontwikkeling heb ik me verdiept in verschillende methodes voor authenticatie, waaronder:
* JWT (JSON Web Token)
* Sessions (Sessies via Express-session)

**Keuze: Sessies vs. JWT**
Na een afweging heb ik gekozen voor sessies in plaats van JWT, omdat:
* ✅ Overgelegd met Danny en kwam achter dat JWT vooral handig voor gevoelige functies zoals chatten.
* ✅ JWT is vooral handig voor API’s en single-page applications waar stateless authenticatie nodig is.
* ✅ Sessies maken gebruik van cookies en slaan minder gevoelige data op aan de clientzijde, wat veiliger is.

**De routes die ik heb ontwikkeld voor deze functionaliteiten zijn:**
* POST /users/register – Verwerkt gebruikersregistratie, versleutelt wachtwoorden en slaat gebruikers op in de database.
* POST /users/login – Controleert gebruikersgegevens, vergelijkt wachtwoorden en start een sessie.
* POST /logout – Beëindigt de sessie en redirect naar de homepage.

**Error-handling: Ik heb verschillende foutmeldingen geïmplementeerd, zoals:**
❌ **Onvolledige invoer** – wanneer een gebruiker velden leeg laat.
❌ **Bestaand account **– wanneer een e-mailadres al geregistreerd is.
❌ **Verkeerd wachtwoord **– wanneer de ingevoerde gegevens niet kloppen.

### Beoordeling:
Het authenticatie prototype is nog niet volledig functioneel, de registratie en inloggen naast errorhandeling zijn goed geoptimaliseerd en gebruiksvriendelijk, waardoor het concept volledig tot leven komt en klaar is voor stakeholders.
wat nog ontbreekt en waar ik vast loops dat eredirectie na het inloggen naar de profile pagina nog niet werkt.

## Samen Ontwerpen
Tijdens de ontwikkeling van deze functionaliteit heb ik strategische hulp gevraagd aan:
👥 **Teamleden** – om te overleggen over de beste aanpak voor sessiebeheer.
👨‍🏫**Docenten** – voor advies over het verschil tussen sessies en JWT en best practices voor authenticatie in ons project.
📚 **Online bronnen** – documentatie van Express-session en bcrypt voor wachtwoordversleuteling.

### Hulpvragen die ik wil stellen:
1. Hoe implementeer ik filters die meerdere alcoholsoorten tegelijk kunnen selecteren zonder dat het UI beïnvloedt? beter een dropdown met checkboxes of pill filter?
2. Wat is Indexering precies?
3. Hoe kan ik filteropties dynamisch updaten op basis van beschikbare cocktails in de database?

### taken:
1. Wachtwoord vergeten feature.
2. Reviews.

# Week 6
in deze week heb ik mij gericht op het verbeteren en uitbreiden van de functionaliteiten in onze app. dit omvat het werkend krijgen van de uitlogfunctionaliteit, het implementeren van flashberichten ipv json berichten voor gebruikersfeedback, en het uitbreiden van de database met een reviewsysteem. Daarnaast heb ik een functie gemaakt voor het omrekenen van eenheden en het berekenen van de sterkte van de cocktail.

### **Functionaliteiten die ik heb ontwikkeld:**
* **Uitloggen: **hierbij heb ik flash berichten geïmplementeerd, eerder werkte dit niet omdat ik de response stuurde als json data in de backend.
* **review functionaliteit inclusief styling:** hiervoor heb ik een review model aangemaakt en die model geïmplementeerd in de cocktail model die ik heb aangepast, daarnaast heb ik een functie ontwikkeld voor het omreken van de eenheden naar ml en een functie voor het berekenen van alcohol sterkte en percentage. vervolegens heb ik een POST request gemaakt voor het wijzigen van de cocktail informatie.

### **To do:**
* Cocktails toevoegen aan favorietenCocktails toevoegen aan favorieten.
* Aanbevelingen genereren op basis van opgeslagen cocktails in favorieten.

# Week 7
Deze week heb ik gewerkt aan het verder ontwikkelen van mijn prototype met een focus op cocktails toevoegen aan favorietenlijst en aanbevelingen genereren op basis van opgeslagen cocktails in favorieten.

## **Toevoeging van favorietenfunctionaliteit**
Om gebruikers in staat te stellen hun favoriete cocktails op te slaan, heb ik een POST-route geïmplementeerd waarmee cocktails aan een favorietenlijst kunnen worden toegevoegd. Hiervoor heb ik het gebruikersmodel aangepast door een extra veld toe te voegen voor favorieten. Aan de frontend heb ik een favoriet-knop toegevoegd waarmee gebruikers cocktails kunnen opslaan en verwijderen uit hun lijst.

## **Aanbevelingen genereren**
Om de gebruikerservaring te verbeteren, heb ik een aanbevelingsfunctie ontwikkeld die cocktails suggereert op basis van de favoriete drankjes van de gebruiker. Dit heb ik gerealiseerd met:
1. Een async functie om de favorieten op te halen en de ingrediënten daarvan te vergelijken met de rest van de user cocktails.
2. Een aanpassing van de home-route, zodat aanbevelingen getoond worden.

## **Nieuwe inzichten en uitdagingen**
Deze week heb ik me verdiept in MongoDB Aggregation en overwogen om node-cache te gebruiken om de prestaties te optimaliseren. Een belangrijke les die ik heb geleerd, is het belang van fallback-functies om ervoor te zorgen dat de applicatie altijd relevante content toont.
Een uitdaging waar ik tegenaan liep, was dat de aanbevelingen aanvankelijk niet correct werden weergegeven. Dit kwam doordat ik .map() gebruikte, terwijl de ingrediënten in mijn favorieten-array een complexe datastructuur hadden. De oplossing hiervoor was het gebruik van .flatMap(), waardoor de gegevens correct verwerkt werden.

## **To do**
* de recommendations worden opgehaald en getoond op de homepagina maar zonder de image van de cocktails dus dat wil ik oplossen.
* ik ga met Rens samen kijken naar waarom sommige flash berichten niet worden getoond.
* ik ga de favorieten knop stylen.
* ik ga onderzoek doen naar hoe wij de performance kunnen optimaliseren.
* ik ga kijken naar welke moderatie mogelijk is voor de reviiews.

# Week 8
Deze week heb ik gewerkt aan het ophalen van de api cocktails en opslaan in ons database (ik heb een functie gemaakt en Mariska heeft dit verder opgepakt), daarnaast heb ik mijn recommandatie route en de home pagina route aangepast zodat de gebruiker ook recommendations krijgt vanuit de Api cocktails. Mijn focus lag vooral aan de schoonheid aspect van ons code en het oplossen van problemen met andere features zoals de flashbericht en het tonen van de cocktails afbeelldingen bij recommandaties section.

## MongoDB Aggregation:
1. In mijn implementatie heb ik $match gebruikt om cocktails te filteren op basis van naam en ingrediënten.
* 'ingredients.name': { $in: favoriteIngredients }, om naar cocktails te zoeken met favorieten ingrediënten.
*  _id: { $nin: favorites.map((fav) => fav._id) },    om de favorieten cocktails uit te filteren.
2. $addFields: voegt een nieuw veld matchCount toe dat berekent hoeveel ingrediënten overeenkomen met de favorieten.
* $setIntersection vergelijkt de cocktail-ingrediënten met de favoriete ingrediënten en geeft het aantal overeenkomsten terug.
3. $sort: sorteert de cocktails op basis van het aantal overeenkomende ingrediënten (hoogste eerst). 
4. $limit: Beperkt de resultaten tot maximaal aantal cocktails om performance te verbeteren.

**Waarom deze aanpak?**
*  Efficiëntie: De database voert de filtering en sortering uit, waardoor minder logica nodig is in de backend.

## Node.js Caching
Een belangrijke optimalisatie die ik heb overwogen, maar nog niet heb geïmplementeerd, is caching met Node.js
**Waarom caching?**
Elke keer dat een gebruiker een zoekopdracht uitvoert, wordt een verzoek naar de database gestuurd. Dit kan de server belasten bij veel gebruikers.
het zou voor ons veel voordelen opleveren, zoals:
* het verbeteren van de performance door minder database verzoeken.
* sneller laadtijden bij herhaaldelijke zoekopdrachten.

**Waarom niet geïmplementeerd?**
wij hebben de afbeeldingen gecomprissed en gebruik gemaakt van mongoDb aggregations waardoor de laadtijd is verminderd, en aangezien de korte tijd en dat de app niet daadwerkelijk gebruikt zou worden hebben wij het minder prioriteit gegeven.