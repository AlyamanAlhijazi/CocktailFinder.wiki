````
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



