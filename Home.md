
# Week 3
## **Ideegeneratie**

We begonnen door een mindmap te maken over verschillende onderwerpen die we misschien konden doen, één over hobbies, één over vakanties, en één over recepten. Uiteindelijk hebben wij vanuit recepten een overstap gemaakt naar cocktails. Deze hebben we uiteindelijk gekozen omdat wij vonden dat wij hier het meeste mee konden i.v.m. een leuk uiterlijk van de site, ook vonden het generale idee het leukst.

<img width="482" alt="Screenshot 2025-03-03 at 13 52 19" src="https://github.com/user-attachments/assets/afc50dcc-56d9-40f9-81fc-f6781cc0167b" />

## **Gebruikersbelangen**

- Ingrediënten invoeren → cocktails vinden.  
- Op basis van vibes een suggestie krijgen.  
- Een overzicht krijgen van cocktails met bijbehorende details.  
- Resultaten kunnen sorteren op basis van alcoholpercentage of A-Z.  
- Een gebruiksvriendelijke interface hebben die past bij de doelgroep.  

## **Technische analyse**

**1- eisen van de opdracht:**

- de gebruiker kan een account aanmaken  
- de gebruiker kan inloggen  
- de gebruiker kan meerdere criteria selecteren en zoeken   
- de gebruiker kan de resultaten filteren en/of sorteren  
- gebaseerd op de geselecteerde criteria wordt een match gemaakt tussen gebruiker en content  
- voorkeuren en selecties worden aan het account gekoppeld en opgeslagen

**2- Technische oplossingen:**  
	**Backend**

- *Express.js* om een server op te zetten en API calls te maken.  
- *Dotenv* om de de API sleutel veilig te houden.  
- *Fetch* om dat van ons API op te halen.  
- *EJS* voor dynamische HTML views.  
    
  **Frontend**  
- EJS voor dynamische pagina’s renderen.  
- Tailwind css gebruiken (een framework)  
- Javascript of fetsch API om data op te halen en te tonen  
    
  **Database**  
- MongoDb

**3- interactie met de gebruiker:**

- account aanmaken en inloggen → formulier.  
- zoekfunctie → gebruiker typt ingrediënten ⇒ zoekveld  
- vibe filter → dropdown menu, of pillen filter  
- favorieten opslaan → met een hartje ⇒ komt terecht in MongoDb

**4- structuur van het project:**

📂 **project-tech**  
┣ 📂 **public/** (CSS, JS, afbeeldingen)  
┣ 📂 **views/** (EJS-bestanden)  
┣ 📂 **routes/** (routes voor Express)  
┣ 📜 **server.js** (hoofdserver)  
┣ 📜 **.env** (API-sleutels)  
┣ 📜 **package.json**

**Doelgroep:**   
\- jongvolwassenen die zelf thuis cocktails/drankjes willen maken. (waarschijnlijk niet heel rijk of fancy & weinig verstand van cocktails)

**Welke interacties zijn er nodig:**  
\-Inloggen op account  
\-Voorkeuren voor account aangeven (allergieën)  
\-Wel of geen alcohol  
\-Welke soort alcohol erin  
\-Een cocktail opslaan als favoriet

**Zoeken en filteren:**  
\-Alcohol soorten  
\-Categorie van het drankje  
\-Type glas  
\-Ingrediënten  
\-Aantal ingrediënten  
\-Aanwezigheid van een instructievideo

**Look and feel:**   
*Kleuren***:** Heldere kleuren zoals turquoise, roze, geel, en groen.  
*Typografie***:** Speelse, handgeschreven fonts of ronde sans-serif fonts.  
*Vibe***:** Zomerse beachparty met cocktails in de zon.  
*Inspiratie***:** Tiki bars, Miami Vice, tropische vakanties.

**API**  
De API die we willen gebruiken is:    
[https://www.thecocktaildb.com/api.php](https://www.thecocktaildb.com/api.php)

Het is een van de weinige beschikbare cocktail-API’s, maar tegelijkertijd ook zeer uitgebreid, met veel tags en details over de drankjes.

**per drankje hebben we deze info  (voorbeeld):**  
"idDrink": "12776",  
      "strDrink": "Melya",  
      "strDrinkAlternate": null,  
      "strTags": null,  
      "strVideo": null,  
      "strCategory": "Coffee / Tea",  
      "strIBA": null,  
      "strAlcoholic": "Non alcoholic",  
      "strGlass": "Coffee mug",  
      "strInstructions": "Brew espresso. In a coffee mug, place 1 teaspoon of unsweetened powdered cocoa, then cover a teaspoon with honey and drizzle it into the cup. Stir while the coffee brews, this is the fun part. The cocoa seems to coat the honey without mixing, so you get a dusty, sticky mass that looks as though it will never mix. Then all at once, presto\! It looks like dark chocolate sauce. Pour hot espresso over the honey, stirring to dissolve. Serve with cream.",  
      "strInstructionsES": "Prepara café expreso. En una taza de café, coloca 1 cucharadita de cacao en polvo sin azúcar, luego cubre una cucharadita con miel y rocíala en la taza. Revuelve mientras se prepara el café, esta es la parte divertida. El cacao parece cubrir la miel sin mezclarse, por lo que se obtiene una masa polvorienta y pegajosa que parece que nunca se mezclará. Entonces, de repente, ¡listo\! Parece salsa de chocolate amargo. Vierta el espresso caliente sobre la miel, revolviendo para que se disuelva. Servir con crema.",  
      "strInstructionsDE": "Espresso zubereiten. In eine Kaffeetasse 1 Teelöffel ungesüßten, pulverisierten Kakao geben, dann einen Teelöffel Honig in die Tasse träufeln. Rühren Sie um, während der Kaffee brüht, das ist der lustige Teil. Der Kakao scheint den Honig ohne Mischen zu überziehen, so dass Sie eine dichte, klebrige Masse erhalten, die aussieht, als würde sie sich nie vermischen. Dann auf einmal, presto\! Es sieht aus wie dunkle Schokoladensoße. Heißen Espresso über den Honig gießen und unter Rühren auflösen. Mit Sahne servieren.",  
      "strInstructionsFR": null,  
      "strInstructionsIT": "Prepara l'espresso.\\r\\nIn una tazza da caffè, mettete 1 cucchiaino di cacao amaro in polvere, quindi coprite un cucchiaino con del miele e versatelo nella tazza.\\r\\nMescola mentre il caffè si prepara, questa è la parte divertente.\\r\\nIl cacao sembra ricoprire il miele senza mescolarsi, quindi si ottiene una massa polverosa e appiccicosa che sembra non si mescolerà mai.\\r\\nVersare l'espresso caldo sul miele, mescolando per scioglierlo.\\r\\nServire con la panna.",  
      "strInstructionsZH-HANS": null,  
      "strInstructionsZH-HANT": null,  
      "strDrinkThumb": "https://www.thecocktaildb.com/images/media/drink/xwtptq1441247579.jpg",  
      "strIngredient1": "Espresso",  
      "strIngredient2": "Honey",  
      "strIngredient3": "Cocoa powder",  
      "strIngredient4": null,  
      "strIngredient5": null,  
      "strIngredient6": null,  
      "strIngredient7": null,  
      "strIngredient8": null,  
      "strIngredient9": null,  
      "strIngredient10": null,  
      "strIngredient11": null,  
      "strIngredient12": null,  
      "strIngredient13": null,  
      "strIngredient14": null,  
      "strIngredient15": null,  
      "strMeasure1": null,  
      "strMeasure2": "Unsweetened ",  
      "strMeasure3": null,  
      "strMeasure4": null,  
      "strMeasure5": null,  
      "strMeasure6": null,  
      "strMeasure7": null,  
      "strMeasure8": null,  
      "strMeasure9": null,  
      "strMeasure10": null,  
      "strMeasure11": null,  
      "strMeasure12": null,  
      "strMeasure13": null,  
      "strMeasure14": null,  
      "strMeasure15": null,  
      "strImageSource": null,  
      "strImageAttribution": null,  
      "strCreativeCommonsConfirmed": "No",  
      "dateModified": "2015-09-03 03:32:59"

## **Job Stories**

Wanneer ik een feestje organiseer  
wil ik snel een cocktail kunnen vinden die past bij de voorkeuren van mijn gasten  
zodat ik indruk kan maken met een leuke en unieke drank.

Wanneer ik thuis zin heb in een cocktail  
wil ik een cocktail maken op basis van ingrediënten die ik al heb  
zodat ik zonder naar de winkel te gaan een cocktail kan drinken

wanneer ik niet weet welke cocktail ik wil drinken,  
wil ik lekkere drankjes aangeraden krijgen gebaseerd op mijn voorkeuren,  
zodat ik makkelijk een keuze kan maken over wat ik ga drinken.

wanneer ik niet weet hoe ik een cocktail moet maken,  
wil ik een simpele uitleg die makkelijk te volgen is,  
zodat ik zelf met gemak cocktails kan maken.

Wanneer ik zin heb in meerdere bepaalde ingrediënten  
wil ik op basis van deze ingrediënten een drankje kunnen maken  
zodat ik een drankje kan drinken die voldoet aan de smaken waar ik zin in had 

Wanneer ik een cocktail maak die ik lekker vond,  
wil ik deze kunnen opslaan in mijn favorietenlijst,  
zodat ik deze later gemakkelijk kan terugvinden en opnieuw kan maken.

wanneer ik allergisch ben voor een ingrediënt,  
wil ik geen recommendations met dat ingrediënt er in,  
zodat ik niet doodga.



# Week 4
## Lo-fi schermen eerste varianten
Wij zijn begonnen door allemaal individueel onze eigen Lo-fi schermen te maken, zodat we later al deze ideeën samen kunnen voegen. Omdat we denken dat de gebruiker de site grotendeels op hun telefoon zou gebruiken, aangezien ze waarschijnlijk in de keuken staan en niet de tijd hebben om heen en weer naar een computer te lopen, gaan we onze schermen en site optimaliseren voor telefonisch gebruik. 
![IMG_0036](https://github.com/user-attachments/assets/5b1773da-ff65-4307-ac49-44ee0ef51921)
![WhatsApp Image 2025-03-03 at 12 16 25](https://github.com/user-attachments/assets/55b572a5-7c6a-400d-99c7-a8c1eb52a601)


## Features die we in de app willen
### Op de homepage
- Hoogst gerated cocktails op homepage en dan kan de gebruiker filteren en sorteren
- upload eigen recept
- Profiel
- Knop naar opgeslagen cocktails
- Cocktail van de week
- Meerdere aantrekkende kopjes met soorten cocktails
- zoekbalk 

### Op profielpagina
- Plek waar de gebruiker zijn/haar voorkeuren kan doorgeven
- Gemiddelde rating van jouw cocktails
- upload eigen recept
- Dingen om je profiel aan te passen

### Receptenpagina
- Info cocktail
- Instructies 
- Ingredientenlijst met optie om af te vinken
- Optie om review te schrijven
- Timer

## Gebruikersonderzoek
Om te bepalen of onze app gewild is bij onze doelgroep en of zij de features overbodig vinden of missen, hebben wij besloten om de doelgroep te interviewen. Deze vragen hebben wij daarvoor opgesteld:


### Vragen

1. Hoe kies jij meestal een cocktail als je thuis of op een feestje bent?

2. Wat vind je belangrijk bij het zoeken naar een cocktailrecept? (bijvoorbeeld: snelheid, ingrediënten, smaakprofiel)

3. Heb je ooit een cocktail gemaakt met een recept van internet? Hoe was die ervaring?

4. Wat zou jou overtuigen om deze app te gebruiken in plaats van gewoon online een recept op te zoeken?

5. Wat zou je handig vinden om direct op de homepage te zien als je de app opent?

6. Zou je het leuk vinden om je eigen cocktailrecepten te kunnen uploaden en delen met anderen? Waarom wel/niet?

7. Hoe belangrijk zou het voor jou zijn om cocktailsuggesties te krijgen op basis van jouw smaakvoorkeuren?

8. Zou je het nuttig vinden om een profiel te hebben waar je jouw favoriete cocktails en voorkeuren kunt opslaan? Waarom wel/niet?

9. Vind je het interessant om te zien hoe andere gebruikers jouw cocktails beoordelen?

10. Wat verwacht je te zien op een cocktailreceptpagina?

11. Wat zou je handig vinden om tijdens het maken van een cocktail bij de hand te hebben? (bijv. een timer, afvinkbare ingrediëntenlijst, alternatieven)

12. Heb je ooit een recept niet geprobeerd omdat het te ingewikkeld leek? Wat had dat makkelijker kunnen maken?

13. Welke functies spreken je het meest aan in deze app en waarom?

14. Zijn er features waarvan je denkt: dit zou ik niet gebruiken? Waarom?

15. Mis je nog iets in deze app dat het leuker of handiger zou maken voor jou?

## De interviews
We hebben vervolgens een paar van onze vrienden/kennissen die een interesse hebben in het maken van cocktails deze vragen gesteld.

### Kate
**1. Hoe kies jij meestal een cocktail als je thuis of op een feestje bent?**
Meestal kijk ik gewoon wat we in huis hebben en zoek dan een recept op basis van die ingrediënten. Soms probeer ik gewoon wat uit, maar meestal wil ik wel een beetje een richtlijn.

**2. Wat vind je belangrijk bij het zoeken naar een cocktailrecept?**
Het moet simpel en snel te maken zijn. Als ik een recept zie met allemaal gekke siropen of dingen die ik nooit in huis heb, haak ik meteen af.

**3. Heb je ooit een cocktail gemaakt met een recept van internet? Hoe was die ervaring?**
Ja, best vaak. Soms werkt het goed, maar andere keren mislukken ze totaal omdat ik bijvoorbeeld niet de juiste verhoudingen had of omdat ik iets moest vervangen.

**4. Wat zou jou overtuigen om deze app te gebruiken in plaats van gewoon online een recept op te zoeken?**
Als ik bijvoorbeeld meteen kan filteren op wat ik in huis heb en dan gelijk zie wat ik kan maken. Of als ik makkelijk kan opslaan welke cocktails ik lekker vond.

**5. Wat zou je handig vinden om direct op de homepage te zien als je de app opent?**
Iets van "Cocktail van de week" of een paar snelle suggesties. Ik wil niet te veel moeten zoeken.

**6. Zou je het leuk vinden om je eigen cocktailrecepten te kunnen uploaden en delen met anderen?**
Misschien wel, maar ik weet niet of ik het echt zou gebruiken. Ik ben niet echt een cocktail-expert.

**7. Hoe belangrijk zou het voor jou zijn om cocktailsuggesties te krijgen op basis van jouw smaakvoorkeuren?**
Dat zou handig zijn, vooral als het echt goed aansluit bij wat ik lekker vind.

**8. Zou je het nuttig vinden om een profiel te hebben waar je jouw favoriete cocktails en voorkeuren kunt opslaan? Waarom wel/niet?**
Ja, dat lijkt me best chill. Dan hoef ik niet steeds opnieuw te zoeken naar die paar cocktails die ik echt lekker vond.

**9. Vind je het interessant om te zien hoe andere gebruikers jouw cocktails beoordelen?**
Ja, maar ik zou niet echt actief mijn eigen recepten delen, denk ik.

**10. Wat verwacht je te zien op een cocktailreceptpagina?**
Een duidelijke ingrediëntenlijst, stappenplan en misschien een video.

**11. Wat zou je handig vinden om tijdens het maken van een cocktail bij de hand te hebben?**
Een afvinkbare ingrediëntenlijst klinkt handig, vooral als je snel wilt checken of je alles hebt.

**12. Heb je ooit een recept niet geprobeerd omdat het te ingewikkeld leek?**
Ja, als er te veel exotische ingrediënten in zitten die ik niet heb, zoek ik gewoon een ander recept.

**13. Welke functies spreken je het meest aan in deze app en waarom?**
De mogelijkheid om cocktails te zoeken op basis van wat je al in huis hebt.

**14. Zijn er features waarvan je denkt: dit zou ik niet gebruiken?**
Misschien het recepten uploaden, maar dat ligt meer aan mij.

**15. Mis je nog iets in deze app dat het leuker of handiger zou maken voor jou?**
Misschien een soort ‘cocktail van de maand’ met een uitleg waarom die goed is.

### Miel
**1. Hoe kies jij meestal een cocktail als je thuis of op een feestje bent?**
Ik kijk meestal naar wat mensen om me heen willen drinken. Als het een feestje is, wil ik iets maken wat makkelijk voor een groep werkt.

**2. Wat vind je belangrijk bij het zoeken naar een cocktailrecept?**
Het moet een beetje speciaal zijn, maar niet te ingewikkeld. Ik wil niet 10 minuten bezig zijn per glas.

**3. Heb je ooit een cocktail gemaakt met een recept van internet? Hoe was die ervaring?**
Ja, en meestal lukt het prima. Maar soms kom ik er halverwege achter dat ik een essentieel ingrediënt mis.

**4. Wat zou jou overtuigen om deze app te gebruiken in plaats van gewoon online een recept op te zoeken?**
Als het sneller werkt en ik niet door honderd irrelevante recepten hoef te scrollen.

**5. Wat zou je handig vinden om direct op de homepage te zien als je de app opent?**
Een lijst met populaire cocktails en een zoekfunctie die direct werkt.

**6. Zou je het leuk vinden om je eigen cocktailrecepten te kunnen uploaden en delen met anderen?**
Ja, vooral als het goed wordt weergegeven en mensen kunnen reageren of feedback kunnen geven.

**7. Hoe belangrijk zou het voor jou zijn om cocktailsuggesties te krijgen op basis van jouw smaakvoorkeuren?**
Lijkt me handig, vooral als het suggesties geeft op basis van eerdere cocktails die ik heb geprobeerd.

**8. Zou je het nuttig vinden om een profiel te hebben waar je jouw favoriete cocktails en voorkeuren kunt opslaan? Waarom wel/niet?**
Ja, want als ik iets goeds heb gemaakt, wil ik het snel terug kunnen vinden.

**9. Vind je het interessant om te zien hoe andere gebruikers jouw cocktails beoordelen?**
Ja, dat maakt het wel leuker en interactiever.

**10. Wat verwacht je te zien op een cocktailreceptpagina?**
Een duidelijke indeling, geen lange verhalen. Gewoon snel de info die ik nodig heb.

**11. Wat zou je handig vinden om tijdens het maken van een cocktail bij de hand te hebben?**
Een timer als een cocktail iets moet shaken of rusten.

**12. Heb je ooit een recept niet geprobeerd omdat het te ingewikkeld leek?**
Ja, vooral als het ingrediënten vereist die ik waarschijnlijk nooit meer ga gebruiken.

**13. Welke functies spreken je het meest aan in deze app en waarom?**
Favorieten opslaan en een goede zoekfunctie.

**14. Zijn er features waarvan je denkt: dit zou ik niet gebruiken?**
Misschien het uploaden van eigen recepten, maar dat hangt af van hoe goed het werkt.

**15. Mis je nog iets in deze app dat het leuker of handiger zou maken voor jou?**
Misschien een boodschappenlijstje functie, zodat ik weet wat ik nog moet halen.

### Nicolas
**1. Hoe kies jij meestal een cocktail als je thuis of op een feestje bent?**
Ik zoek vaak nieuwe dingen om uit te proberen, meestal via social media of YouTube.

**2. Wat vind je belangrijk bij het zoeken naar een cocktailrecept?**
Ik wil zien hoe het eruitziet en of het er interessant uitziet om te maken.

**3. Heb je ooit een cocktail gemaakt met een recept van internet? Hoe was die ervaring?**
Ja, en meestal was het een succes. Maar soms kloppen de hoeveelheden niet helemaal.

**4. Wat zou jou overtuigen om deze app te gebruiken in plaats van gewoon online een recept op te zoeken?**
Als het inspiratie biedt en ik makkelijk nieuwe dingen kan ontdekken.

**5. Wat zou je handig vinden om direct op de homepage te zien als je de app opent?**
Een paar trending cocktails en iets wat me kan verrassen.

**6. Zou je het leuk vinden om je eigen cocktailrecepten te kunnen uploaden en delen met anderen?**
Ja, zeker!

**7. Hoe belangrijk zou het voor jou zijn om cocktailsuggesties te krijgen op basis van jouw smaakvoorkeuren?**
Best wel, vooral als het helpt om nieuwe smaken te ontdekken.

**10. Wat zou je handig vinden om tijdens het maken van een cocktail bij de hand te hebben?**
Een optie om alternatieve ingrediënten te krijgen als ik iets niet heb.

**15. Mis je nog iets in deze app dat het leuker of handiger zou maken voor jou?**
Misschien een optie om cocktails te vergelijken.

## **Nieuwe technische analyse**
Op basis van de interviews en de feedback sessie van vorige week hebben we nieuwe features die wij willen verwerken in onze site.

**Wat hebben we nodig**
- Zoeksysteem op basis naam van Cocktail
- Beoordelingsysteem met sterren
- Random cocktail button
- Alle cocktails filteren
- Alle cocktails sorteren
- Formulier voor gebruiker om account te maken
- Formulier voor gebruiker om recept te uploaden
- Manier op Cocktails op te slaan

**Welke soort filters**
- Soorten alchohol
- Soort glas
- Mock/cocktail 

**Welke soort sorteren**
- Beoordeling
- Sterkte Drankje
## **Bevindingen uit de interviews**
**Zoeksysteem op basis van de naam van een cocktail**
Kate zoekt vaak cocktails die ze eerder ergens zag, Miel wil snel een drankje vinden zonder te scrollen, en Nicolas zoekt vooral bekende klassiekers. Een zoekfunctie maakt dit makkelijker.

**Beoordelingssysteem met sterren**
Miel en Nicolas willen op basis van beoordelingen de beste cocktails vinden, terwijl Kate het handig vindt om snel populaire drankjes te zien.

**Random cocktail button**
Kate en Miel willen soms verrast worden, terwijl Nicolas het vooral leuk vindt als hij met vrienden iets nieuws wil proberen.

**Filters: Soort alcohol, soort glas, mocktail/cocktail**
Kate filtert op alcoholsoort, Miel op glas (afhankelijk van wat hij heeft), en Nicolas wil makkelijk mocktails kunnen vinden.

**Sorteren: Beoordeling, sterkte van het drankje**
Nicolas wil sorteren op beoordelingen, Miel op sterkte zodat hij kan kiezen tussen lichte en sterke drankjes. Kate vindt beide opties handig.

**Formulier voor gebruiker om account te maken**
Kate wil haar favorieten opslaan, Nicolas maakt een account als dat kan, en Miel wil sneller toegang tot eerder bekeken recepten.

**Formulier voor gebruiker om recept te uploaden**
Kate wil haar creaties delen, Nicolas bekijkt liever die van anderen, en Miel zou uploaden als het snel en makkelijk gaat.

**Manier om cocktails op te slaan**
Kate en Nicolas willen hun favorieten makkelijk terugvinden, en Miel vindt een persoonlijk receptenboek handig.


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

## **Low-fi schermen in Figma** 
We hebben dus gekozen om eerst onze focus te leggen op het maken en laten werken van schermen op mobiel formaat, omdat wij ervan uitgaan dat de meeste gebruikers het op hun telefoon gaan gebruiken. Ook daarom hebben wij de navigatie onder aan het scherm gezet, omdat de gebruiker dan makkelijker bij deze knoppen kan. 

-Home pagina:

Dit is het startscherm van de app waar gebruikers door cocktails kunnen bladeren. Gebruikers kunnen zoeken naar een cocktail, de populairste cocktails bekijken of een willekeurige cocktail kiezen via de knop "I'd like a suprise!". Er is ook een sectie "All Cocktails" die alle beschikbare cocktails toont.
-Detail pagina:

Op deze pagina kunnen gebruikers meer informatie zien over een specifieke cocktail, zoals de naam, het type glas, en een korte uitleg. De gebruiker kan de ingrediënten en stappen voor het maken van de cocktail bekijken via de tabs "Ingredients" en "Steps". Daarnaast kunnen ze de cocktail beoordelen met sterren.

-Profiel pagina:

Dit scherm toont de profielfoto en naam van de gebruiker. Het geeft een overzicht van het profiel zonder extra details. Er is een "Instellingen" knop waarmee de gebruiker zijn of haar profiel kan bewerken.
-Profiel bewerken (pop-up):

Wanneer de gebruiker op "Instellingen" klikt, verschijnt er een pop-up waarin ze hun gebruikersnaam, naam, geboortedatum en e-mailadres kunnen wijzigen. Er zijn knoppen om de wijzigingen op te slaan ("Save") of te annuleren ("Edit").

-Recept maken pagina:

Dit scherm biedt de mogelijkheid om een nieuw cocktailrecept aan te maken. Gebruikers moeten de naam van de cocktail, het type glas, of het alcoholisch of niet-alcoholisch is, en de ingrediënten invullen. Daarnaast kunnen ze een foto van de cocktail uploaden en de stappen voor het maken van de cocktail toevoegen. Het scherm bevat knoppen voor het opslaan of annuleren van het recept.
![image](https://github.com/user-attachments/assets/55065c01-e692-4bea-bb2c-7b805784bf60)

## Styling

Zoals eerder benoemt, willen wij voor een beetje een 'summer cocktail' vibe gaan. Hierbij hebben wij wat kleuren uitgekozen die wij wel denken te passen hierbij.

![mogelijkstijlblad](https://github.com/user-attachments/assets/16ed3b1f-6589-43c1-b389-58d6ecb8baca)

Deze kleuren brengen volgens ons het beste dit zomerse gevoel over en nodigen uit om op de site te blijven

We willen ook nog even met de doelgroep dubbel checken of zij deze kleuren goed vinden passen, of zij misschien een ander beeld erbij hebben
 

## **Feedback 7 maart**
Over het algemeen hebben we zeer goede feedback ontvangen en kunnen we hiermee verder.
Op de receptenpagina is het een goed idee om de uitklapbare weergave voor ingrediënten en stappen weg te laten. Omdat deze onderdelen inhoudelijk belangrijk zijn, is het beter om ze gedetailleerd en volledig weer te geven. Dit maakt het duidelijker voor de gebruiker en vaak wordt de dropdowm menu gebruikt om dingen te selecteren. Op basis van de feedback moet deze pagina opnieuw worden ontworpen.

Wat betreft het begin van het programmeerproces vroegen we hoe we het beste konden starten. Het antwoord was om te beginnen met de volgende indeling:

1-API-oproep
2-Alle cocktailsoorten binnen halen. 
3-Receptenpagina (weergave en functionaliteit).
4-Alles met betrekking tot inloggen.
5-Top rated cocktails.

# Week 5

## Definitieve styling
We hebben nog gevraagd aan onze doelgroep of zij de kleuren die wij kiezen passen bij de site die we willen bouwen. Daar kregen we te horen dat de kleuren wel erbij passen, maar ze vinden het belangrijk dat de app niet overdreven kleurrijk is. Daarom hebben wij besloten om de app wel een minimalistische feel te geven: alleen elementen zoals buttons, nav bar etc. zullen een van de kleuren hebben. De achtergrond zal waarschijnlijk wit zijn. 

Vervolgens moesten we een besluit maken op het lettertype, we hebben meerdere uitgekozen en uitgeprobeerd, en uiteindelijk eentje gekozen.

### Lobster
Lobster heeft een sierlijke, handgeschreven stijl die een vintage en klassieke uitstraling geeft. We vonden het in eerste instantie goed passen bij het speelse en tropische thema van onze app, maar tijdens tests merkten we dat het minder goed leesbaar was in langere teksten. Bovendien gaf het een te informele uitstraling, terwijl we een balans wilden tussen speels en modern.

### Montserrat
Montserrat is een modern en strak lettertype dat er professioneel uitziet. Het zou een goede keuze zijn geweest als we een meer luxe en high-end uitstraling wilden, zoals bij een exclusieve cocktailbar. Maar omdat onze app een relaxte en toegankelijke sfeer moet hebben, vonden we het te formeel en niet speels genoeg.

### Pacifico
Pacifico heeft een handgeschreven, bijna tropische uitstraling, wat op het eerste gezicht goed leek te passen bij het thema van de app. Toch merkten we dat het in de interface al snel onduidelijk werd, vooral bij kleine teksten. Ook gaf het een iets te losse, bijna rommelige uitstraling, waardoor het niet goed aansloot bij de moderne en georganiseerde opzet van onze app.

### Definitieve font
Uiteindelijk hebben we besloten om het lettertype Nunito te gebruiken, Nunito heeft een ronde en zachte uitstraling, wat zorgt voor een toegankelijke en uitnodigende sfeer. Dit past goed bij de speelse en tropische uitstraling van onze site. Ook is het lettertype goed leesbaar, wat belangrijk is voor onze gebruiker als zij een recept willen volgen.

### Definitief stijlblad
Op basis van dit allemaal hebben we ook nog een definitief stijlblad gemaakt

![Frame 1-3](https://github.com/user-attachments/assets/f41f69d5-cb75-47e0-ae45-db625bd13f5d)

Hieruit kunnen we direct onze button styling etc halen. Het ziet er een beetje anders uit dan hoe wij onze eerste hi-fi schermen hebben gemaakt; wij hebben ervoor gekozen om een off-white kleur als achtergrond te nemen, en zoals eerder gezegd vooral de knoppen kleuren te geven met een gradient om het tropische gevoel te recreëren

## Uploaden van recepten
We wilden natuurlijk de feature hebben dat gebruikers hun eigen recepten kunnen uploaden. Hierbij willen we dat de gebruiker een naam, een foto, de instructies, en de ingrediënten kunnen uploaden. Voor het uploaden van een foto moeten we gebruik maken van multer. Die slaat fotos op in en koppelt deze aan de informatie in de database. 

We hebben hiervoor een schema aangemaakt voor de 'userCocktail' deze kunnen we mogelijk nog aanpassen, zodat wij ook later de informatie op een juiste manier kunnen displayen. Momenteel ziet dit schema er zo uit:
<img width="384" alt="Screenshot 2025-03-17 at 11 27 55" src="https://github.com/user-attachments/assets/041f4c38-fd24-4ad5-a2c6-d46d7ee2c364" />

Maar wij weten nog niet zeker of de tags goed zijn momenteel, vooral bij ingrediënten en measurements, want bij de data in onze API wordt elk ingredient en de measurement in een aparte tag gezet en wij weten niet zeker hoe wij dit het beste gaan na bootsen in ons eigen schema. 

Vervolgens, als de gebruiker een cocktail heeft ingevuld, wordt deze gedisplayed op een aparte pagina met alle gebruikerscocktails. Eerst wilden we niet per se dat hier een aparte pagina voor zou werden aangemaakt. Maar we willen graag feedback hier op ontvangen, om te kijken wat andere mensen fijn zouden vinden.

# Week 6

## Verbetering uploaden van cocktails

Zoals vorige week benoemd, willen wij het cocktail-schema aanpassen zodat het beter aansluit op de data van de API. Dit hebben wij ervan gemaakt:

<img width="196" alt="Screenshot 2025-03-23 at 15 42 59" src="https://github.com/user-attachments/assets/fc805ee5-56dd-423b-952b-d3ed875690d2" />

De tags die wij nu gebruiken komen beter overeen met de API. Dit zorgt ervoor dat we de data van user cocktails op dezelfde manier kunnen weergeven als die van de API-cocktails. Voor dit geüpdatete schema hebben wij ook een vernieuwd uploadformulier nodig. Hier kan de gebruiker de naam, foto, instructies, etc. toevoegen. Bij het ingrediënten-gedeelte kan hij/zij op een knop klikken om een ingrediënt toe te voegen of te verwijderen. Per ingrediënt geeft hij/zij dan aan hoeveel en in welke eenheid deze hoeveelheid is. Ook geeft hij/zij aan of het een alcoholisch ingrediënt is en hoe sterk het is. Dit kunnen wij later gebruiken om de drankjes te sorteren op sterkte.

## Detail-/instructiepagina

De gebruiker wil natuurlijk de instructies van de cocktail zien om deze te bereiden. Daarvoor moet natuurlijk wel de juiste cocktail worden getoond op onze instructies.ejs-pagina. Deze instructiepagina bevat nu alleen nog de naam, foto, ingrediënten en instructies. Later willen wij ook een knop toevoegen waarmee je de cocktail kunt opslaan, een share-optie en een mogelijkheid om hem te beoordelen.

Daarnaast willen wij dat de gebruiker óf de instructies óf de ingrediënten kan zien, maar niet allebei tegelijk. De gebruiker krijgt hiervoor een knop om tussen deze weergaven te wisselen. Dit doen we om het recept zo overzichtelijk mogelijk te houden. Momenteel lopen we alleen tegen een probleem aan waarbij de JavaScript niet correct linkt met de pagina, waardoor we dit nog niet kunnen implementeren.

## Random cocktail generator

Uit onze interviews aan het begin van het project kwamen we erachter dat er behoefte was aan een optie om een cocktail te laten kiezen. Daarom hadden wij in onze hi-fi schermen een "random cocktail"-knop verwerkt. Zo kan de gebruiker, wanneer hij/zij geen idee heeft wat te maken, een willekeurige cocktail krijgen.

Daarna was het een kwestie van deze functionaliteit in de site programmeren. Wanneer een gebruiker op de knop klikt, wordt hij/zij doorgestuurd naar /random. In deze route zit een functie die een 10% kans geeft om een user cocktail te tonen; anders wordt een API-cocktail gekozen. Dit hebben we zo gedaan omdat er veel meer API-cocktails zijn in vergelijking met user cocktails. Zo krijgt de gebruiker niet steeds dezelfde cocktails te zien. Vervolgens wordt de instructiepagina met deze random cocktail gerenderd.

## Filteren en ophalen api cocktails
de filters werken als volgt:
eerst roep je de functie filteren aan en wordt fetchLetter aangeroepen
<img width="342" alt="Screenshot 2025-04-03 at 15 58 55" src="https://github.com/user-attachments/assets/04279690-8c8a-46f1-a471-adae408103e6" />

in de functie fetchLetter word voor elke letter in het alphabet een lijst met cocktails opgevraagt uit de API en dit wordt gecombineerd tot 1 lijst
(het moet per letter omdat ik niet alles in 1 keer op kan vragen en het kan niet via een filter opgevraagt worden uit de API omdat ik dan per cocktail alleen het id, de naam en de foto krijg, en niet alle info. eerst hadden we het wel via een filter maar dit is veranderd omdat we daardoor bij het verdere filteren elke cocktail moesten opzoeken met het id om alle info over die cocktail te krijgen.) 

<img width="919" alt="Screenshot 2025-04-03 at 15 58 39" src="https://github.com/user-attachments/assets/48d86110-40c1-45f8-ab4b-3f94ce99eaf4" />

vervolgens worden de filters toegepast en wordt daarmee de lijst met cocktails gefiltert.

<img width="637" alt="Screenshot 2025-04-03 at 15 58 01" src="https://github.com/user-attachments/assets/f303b270-6fa1-4967-9eb0-d09cbf3922d9" />

je krijgt nu een lijst met de gefilterde cocktails terug

om de variabelen te bepalen waar de filters op gebaseert zijn hebben we een form in ejs gemaakt

<img width="820" alt="Screenshot 2025-04-03 at 16 19 48" src="https://github.com/user-attachments/assets/a75e43af-0cc0-4eaf-8c20-04cf3cd776e4" />

vervolgens gebruiken we de  javscript om de ingevulde waardes op te halen en de goede waardes mee te sturen wanneer het form ge-submit wordt. en dan kunnen we in de server deze waardes opslaan in de correcte variabelen

<img width="371" alt="Screenshot 2025-04-03 at 15 58 19" src="https://github.com/user-attachments/assets/83f68d28-217e-474a-bff6-0c867237c95d" />


# Week 7
## Testplan
Wij willen onze huidige features, die wij kunnen testen, testen bij mede-leerlingen uit de klas. De meest prominente features die wij willen testen is het uploaden van recepten en het achterlaten van een review.

Wij zijn hiervoor van plan om 2 jobstories voor te lezen en voor de rest geen context te geven, zo kunnen we zien hoe een gebruiker dit denkt te moeten doen en of dit process soepel verloopt.


### Gekozen jobstorsies

Wanneer ik een lekkere cocktail heb gemaakt 
wil ik dat ik deze kan delen
Zodat andere mensen mijn lekkere cocktail ook kunnen 


Wanneer ik een cocktail heb gemaakt 
Wil ik een review achter kunnen laten
zodat ik andere mensen kan afraden of aanraden om deze te maken

### Wat wij verwachten dat gaat gebeuren
1. Gebruiker logt in op de app.
2. Gebruiker navigeert naar de pagina voor het uploaden van recepten.
3. Gebruiker vult de velden in (naam van het recept, ingrediëntenlijst, bereidingsinstructies).
4. Gebruiker kiest een afbeelding van het recept om te uploaden.
5. Gebruiker klikt op de knop "Uploaden".
6. Systeem geeft een bevestiging van succesvolle upload of toont een foutmelding (indien niet correct ingevuld).
7. Gebruiker navigeert naar de receptpagina om te verifiëren of het recept correct is toegevoegd.

1. Gebruiker navigeert naar een receptpagina.
2. Gebruiker vult een review in (tekst en score).
3. Gebruiker klikt op de knop "Plaats review".
4. Systeem bevestigt dat de review succesvol is geplaatst.
5. Gebruiker navigeert naar de receptpagina om de review te bekijken.
6. Verifiëren of de review correct wordt weergegeven.


## Resultaten test met Mick
### JOB Storie 1:
* gebruiker is aan het uploaden..  hij vraagt zich af of dat alcohol percentage is !! 
* het was onduidelijk 
* het vorm en kleur van de remove en add ingrediënten knopjes 
### JOB Storie 2: 
* Het plaatsen van reviews gaat soepel.
* Het is niet duidelijk of je op ingrediënten of instructies tab zit

## Reviews kunnen schrijven voor de API cocktails
nadat we op de gebruikers cocktails reviews toe konden voegen wouden we dat dat ook kon voor de API cocktails
om deze reviews op te kunnen slaan moet de API cocktail in de database gezet worden.
daarom hebben we een nieuw schema gemaakt waar deze in opgeslagen kunnen worden

<img width="522" alt="Screenshot 2025-04-03 at 15 51 00" src="https://github.com/user-attachments/assets/b968f422-b5c8-4cbf-8b17-6118e4ad2524" />

en we hebben een functie om de API cocktail op te slaan in de database als je het id van de cocktail meegeeft

<img width="500" alt="Screenshot 2025-04-03 at 15 53 45" src="https://github.com/user-attachments/assets/cf11842c-b0d0-4fea-935c-69933e32d702" />

dan om te checken of deze functie uitgevoert moet worden wanneer eer een review achtergelaten wordt hebben we aan bij form om n review achter te laten een if statement gezet die de action aanpast gebaseert op of de cocktail uit de API of database komt

<img width="523" alt="Screenshot 2025-04-03 at 15 52 30" src="https://github.com/user-attachments/assets/3ce1ae4e-847a-4854-b612-471c6ca0bc83" />

we hebben dan in de server de review app. post opgedeeld in 2e en een aparte functie gemaakt voor de review opslaan.

<img width="820" alt="Screenshot 2025-04-03 at 15 51 55" src="https://github.com/user-attachments/assets/48a74da9-3e1d-4427-8aba-cce7d08b7f5e" />

alle info die nodig is wordt opgehaald en als het een API cocktail is wordt die eerst opgeslagen in de database. daarna wordt de review functie uitgevoert

<img width="553" alt="Screenshot 2025-04-03 at 15 51 46" src="https://github.com/user-attachments/assets/2645eaa0-f29b-4ca5-97c8-31c3dfd0071d" />

de review staat nu in de database bij de cocktail en de gemiddelde rating van die cocktail is geupdate.

### Gebruikersgegevens inladen
Deze week hebben we er ook voor gezorgd dat gebruikersgegevens correct worden weergegeven op de profielpagina, zoals hun gebruikersnaam en zelfgemaakte cocktails. Om eigen gemaakte cocktails op de profielpagina te laten zien, hebben we in de /profile route een variabele toegevoegd die alle cocktails ophaalt die door de ingelogde gebruiker zijn gemaakt:

<img width="583" alt="Screenshot 2025-03-31 at 11 34 14" src="https://github.com/user-attachments/assets/4570ca44-3db7-4ec5-922b-44efebda2011" />

Deze kan dan vervolgens gerenderd worden op de EJS-pagina. We willen uiteindelijk ook dat gebruikers hun profiel kunnen aanpassen, inclusief hun gebruikersnaam, e-mail en profielfoto. Dit moet nog verder worden uitgewerkt.

### Laatste puntjes op styling
Verder hebben we veel gewerkt aan de algemene styling van de site. reviews gestyled, een logo ontworpen, en de styling gedaan voor inloggen, registreren, detailpagina’s en het filter. Deze allemaal aan de hand van ons stijlblad en tijdens het ontwerpen vonden wij het belangrijk om de stijging zo minimalistisch mogelijk te maken. Alleen buttons en elementen hebben echt een poppende kleur die het tropische gevoel overbrengen.

### Filterstyling
Bij het filter hebben we ook wat JavaScript toegevoegd, zodat het een knop is waar de gebruiker op kan klikken en die vervolgens over de resultaten heen komt te staan. De JavaScript hiervoor werkt op dezelfde manier als een hamburger menu: wanneer je op de knop klikt, wordt er een class toegevoegd waardoor het filter in beeld komt.

### Update layout uploaden
Uit tests met klasgenoten kregen we feedback dat het uploaden van een cocktail niet helemaal duidelijk was. Ze wisten niet precies wat ze waar moesten invullen en wat welke knop deed. Dit zorgde voor veel verwarring. Daarom hebben we de layout van de invoervelden aangepast, zodat het nu logischer aanvoelt qua plaatsing. Dit willen we nog een keer testen om te kijken of het beter werkt. Ook hebben we de "remove ingredient" knop aangepast naar een kruisje naast het desbetreffende ingrediënt. We hebben hier een stukje JavaScript voor gemaakt dat de dichtstbijzijnde .ingredient-row class verwijdert, zodat altijd het juiste ingrediënt verdwijnt en niet zomaar de laatste.

### Flash messages
Daarnaast hebben we geprobeerd flash messages in te stellen, maar dat werkt nog niet helemaal. We willen dat gebruikers een melding krijgen als ze een fout maken bij het inloggen of registreren. Het is ons wel gelukt om een melding te krijgen als een gebruiker een feature wil gebruiken waarvoor hij/zij ingelogd moet zijn. Dit hebben we gedaan door een isAuthenticated functie te maken:

<img width="534" alt="Screenshot 2025-03-31 at 11 49 19" src="https://github.com/user-attachments/assets/13054584-3700-4931-9508-baa1c95af692" />

Deze checkt of de gebruiker is ingelogd en redirect hem/haar naar de loginpagina als dat niet zo is. We hebben isAuthenticated toegevoegd aan bepaalde app.get en app.post routes. Maar het lukt nog niet om een foutmelding te laten zien als een wachtwoord of login niet klopt. De fout wordt wel gelogd in de terminal, maar verschijnt niet op de pagina zelf.
## **Zoekfunctie**
Toen we de basis voor de zoekopdracht legden, verscheen de ingevoerde inhoud direct in de HTTP-link.   We realiseerden ons dat de reden hiervoor het gebruik van de get methode was en om te voorkomen dat de zoekinhoud in de http link zou verschijnen, schakelden we over van get naar post.
![image](https://github.com/user-attachments/assets/a0edadc9-d40b-4945-aab8-7d94570a25ea)

![image](https://github.com/user-attachments/assets/674c50a3-3a53-4618-a28e-d790499029ce)# week 8

## **Sorteren**
We hebben zowel filteren als sorteren, dus we hebben gekozen voor a-z en z-a sorteren. 
In eerste instantie werd dit doorgegeven in het get home. Maar we hebben ook gemerkt dat de hele pagina wordt vernieuwd als een van de sorterenopties wordt geselecteerd. Het is een beetje storend en niet gebruiksvriendelijk. Een oplossing was om te sorteren op client said en niet server said.
De oude code in serversaid:
![d1da7b1a-9dcf-4155-b832-02a1fe39d7db](https://github.com/user-attachments/assets/1a6aac52-6d42-4cda-87bd-8bc815bda508)

![Uploading Schermafbeelding 2025-04-01 015448.png…]()
De einde resultaat in grooter schermen:

![image](https://github.com/user-attachments/assets/1449495a-aae3-4841-9242-a90c5e305ee1)
De einde resultaat in kleine schermen:
![image](https://github.com/user-attachments/assets/d94cd502-4e31-4b85-9fc4-5ab80c1ab041)
We wilden ervoor zorgen dat naast de alfabetische sortering ook op rating worden ingedeeld, maar omdat database (arrya drinks) geen rating heeft. Wij moeten zoeken met function cocktails.find() om de beoordeling te vinden.
Wij hebben geprobeerd de naam door te geven, maar dat werkte niet en het bleef een lege waarde teruggeven.
Omdat er geen waarde werd teruggegeven, wij wisten niet hoe verder moest gaan en kan bijvoorbeeld niet elke cocktail de juiste beoordeling geven.
Als gevolg daarvan konden wij het niet toevoegen aan de lijst en het gebruiken in script voor sortering.

## Toevoeging van favorietenfunctionaliteit
Om gebruikers in staat te stellen hun favoriete cocktails op te slaan, hebben wij een POST-route geïmplementeerd waarmee cocktails aan een favorietenlijst kunnen worden toegevoegd. Hiervoor is het gebruikersmodel aangepast door een extra veld toe te voegen voor favorieten. Aan de frontend is er een favoriet-knop toegevoegd waarmee gebruikers cocktails kunnen opslaan en verwijderen uit hun lijst.

## Aanbevelingen genereren
Om de gebruikerservaring te verbeteren, hebben wij een aanbevelingsfunctie ontwikkeld die cocktails suggereert op basis van de favoriete drankjes van de gebruiker. Dit hebben wij gerealiseerd met:
* Een async functie om de favorieten op te halen en de ingrediënten daarvan te vergelijken met de rest van de user cocktails.
* Een aanpassing van de home-route, zodat aanbevelingen getoond worden.

## Week 8
### Top cocktail update
Deze week hebben we vooral gefocust op het verbeteren van bestaande functies. Mariska heeft ervoor gezorgd dat API-cocktails nu ook gereviewd kunnen worden, dus hebben we de "top cocktails" functie aangepast zodat deze ook API-cocktails bevat. Dit doen we door eerst de top 5 uit de API te halen en daarna de top 5 uit de database met door gebruikers geüploade cocktails. Vervolgens combineren we deze twee lijsten, sorteren ze op rating en slicen ze terug naar een lijst van 5 cocktails die worden weergegeven:

const combinedTopCocktails = [...dbTopCocktails, ...apiTopCocktails]
  .sort((a, b) => b.averageRating - a.averageRating)
  .slice(0, 5);

### Bug fixing
Daarnaast hebben we een bug gefixt bij het raten van cocktails: de sterren stonden in omgekeerde volgorde, waarbij de eerste ster een 5 was en de vijfde ster een 1. Eerst probeerden we dit op te lossen door de volgorde van de buttons in de EJS file aan te passen, maar dat zorgde voor problemen in de CSS. Uiteindelijk hebben we het gefixt door direction: rtl; toe te voegen, wat de richting van de HTML omdraait en het probleem oploste.

### Favorite button
Verder hebben we de styling van de favorietenknop aangepast. Het heeft nu een strakkere look en togglet correct wanneer een cocktail wordt opgeslagen. We hebben ook een check toegevoegd bij het laden van de route: als de gebruiker is ingelogd, wordt er gecontroleerd of de cocktail als favoriet is opgeslagen. Als dat zo is, wordt de juiste class toegevoegd zodat het hartje gevuld blijft.

### Linters
Tot slot hebben we met linters geprobeerd de CSS schoner te maken. Bijna alle errors zijn opgelost, behalve die over camelCasing etc., omdat we geen tijd meer hadden om al deze namen consistent te maken. We hebben ook Prettier geïnstalleerd en toegepast op de CSS om de code netter te maken


# week 8

Wij hebben in week 8 vooral gewerkt aan de functie om API-cocktails in de favorieten van de gebruiker te kunnen zetten. In het begin hebben wij het een beetje op dezelfde manier aangepakt als de reviews, door weer twee opties te hebben als actie voor het formulier en dus ook weer twee routes.

<img width="695" alt="Screenshot 2025-04-03 at 19 08 17" src="https://github.com/user-attachments/assets/e5e0b842-af72-429b-9c4f-1732860166e5" />
<img width="548" alt="Screenshot 2025-04-03 at 19 08 59" src="https://github.com/user-attachments/assets/7a6b3d95-29b6-41d0-b985-ef60a8665bf4" />


Wij hebben het opslaan van de cocktail in de favorieten ook weer in een aparte functie gezet, zodat we niet onnodig code herhalen. Als de cocktail uit de API komt, voeren wij eerst de functie uit om deze in de database te zetten.

Daarna wordt de functie om de cocktail toe te voegen aan de favorieten uitgevoerd.

<img width="807" alt="Screenshot 2025-04-03 at 19 09 20" src="https://github.com/user-attachments/assets/c4fd8758-a318-4833-b6ff-b4b8db0812dd" />

Het grootste deel van deze functie bestond al voordat wij eraan werkten, maar ons doel was om hier wat dingen aan toe te voegen om ervoor te zorgen dat de API-cocktails die in de database zijn gezet ook opgeslagen konden worden.

Het is helaas niet gelukt om dit te doen.

Het probleem met het opslaan in de favorieten was de referentie naar userCocktails. Wij hebben geprobeerd hier iets mee te doen met refPath, maar kwamen er niet uit.

<img width="669" alt="Screenshot 2025-04-03 at 19 28 44" src="https://github.com/user-attachments/assets/8360355b-559a-45d5-b7d5-19352f474477" />


Daarna hebben wij geprobeerd een extra array te maken om het in op te slaan, maar toen lukte het niet om beide arrays aan te roepen bij de populate functies.

<img width="674" alt="Screenshot 2025-04-03 at 19 30 34" src="https://github.com/user-attachments/assets/3f6ea873-48fd-4284-a564-0c1a005a4cd5" />

Ook ging het waarschijnlijk fout met de ID van de API-cocktails, omdat deze een cijfer was, terwijl het een ObjectId moest zijn. Wij hebben verschillende dingen geprobeerd om het om te zetten van cijfer naar ObjectId, maar het is niet gelukt.

## **Profile stylen aanpassen**
Na dat de baceknd deel van de profile pagina(opslagen resepten in twee lijsten: geuploden resepten en favoriten) heb meer aan de style gewerkt.
![Schermafbeelding 2025-04-01 030748](https://github.com/user-attachments/assets/8ad3d717-e8f4-491f-9426-a4ec7cdcd2df). 

en na paar dingen die aangepast worden:
![Schermafbeelding 2025-04-02 171631](https://github.com/user-attachments/assets/13adb772-6b40-464a-9925-8043dbe1f46d)

## **Instellingen/Profile**
Op de profilepagina kan de gebruiker de registratiegegevens zoals naam en e-mailadres bewerken.
![Schermafbeelding 2025-04-03 023554](https://github.com/user-attachments/assets/3996df96-8598-4677-b4bf-832508f67ac7)
![Schermafbeelding 2025-04-03 001829](https://github.com/user-attachments/assets/7e9f95fe-c4c4-4d92-a2a7-9bd1ca289c76)
![Schermafbeelding 2025-04-03 023353](https://github.com/user-attachments/assets/821125ce-15b2-4d7e-a38e-e456a11e9baa)

Op de profielpagina kan de gebruiker de registratiegegevens, zoals naam en e-mailadres, bewerken. We konden de naam en het e-mailadres wijzigen. Toen we echter een foto van de gebruiker wilden toevoegen, werkte dit niet en zelfs als de foto was geselecteerd, verscheen de naam niet in de Terminal. Toen ik Chatter raadpleegde om uit te zoeken waarom, stond er dat de afbeeldingssleutels vóór de MULter moesten worden doorgegeven, dus ik definieerde het na de MULter, maar het werkte niet. Na vele mislukte pogingen, heb ik het uploaden van een afbeelding voor de gebruiker verwijderd en de huidige afbeelding als stakholder behouden

# Performance
## MongoDB Aggregation:
In ons implementatie voor de recommendations feature hebben wij:
1.  $match gebruikt om cocktails te filteren op basis van naam en ingrediënten.
* 'ingredients.name': { $in: favoriteIngredients }, om naar cocktails te zoeken met favorieten ingrediënten.
* _id: { $nin: favorites.map((fav) => fav._id) }, om de favorieten cocktails uit te filteren.
2. $addFields: voegt een nieuw veld matchCount toe dat berekent hoeveel ingrediënten overeenkomen met de favorieten.
* $setIntersection vergelijkt de cocktail-ingrediënten met de favoriete ingrediënten en geeft het aantal overeenkomsten terug.
3. $sort: sorteert de cocktails op basis van het aantal overeenkomende ingrediënten (hoogste eerst).
4. $limit: Beperkt de resultaten tot maximaal aantal cocktails om performance te verbeteren.
**Waarom deze aanpak?**
Efficiëntie: De database voert de filtering en sortering uit, waardoor minder logica nodig is in de backend.
## Node.js Caching
Een belangrijke optimalisatie die ik heb overwogen, maar nog niet heb geïmplementeerd, is caching met Node.js 
**Waarom caching?** 
Elke keer dat een gebruiker een zoekopdracht uitvoert, wordt een verzoek naar de database gestuurd. Dit kan de server belasten bij veel gebruikers. het zou voor ons veel voordelen opleveren, zoals:
1. het verbeteren van de performance door minder database verzoeken.
2. sneller laadtijden bij herhaaldelijke zoekopdrachten.
**Waarom niet geïmplementeerd?** 
wij hebben de afbeeldingen gecomprissed en gebruik gemaakt van mongoDb aggregations waardoor de laadtijd is verminderd, en aangezien de korte tijd en dat de app niet daadwerkelijk gebruikt zou worden hebben wij het minder prioriteit gegeven.
