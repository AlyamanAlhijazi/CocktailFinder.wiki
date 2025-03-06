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
2. Is de beoordelingen en leaderboard haalbaar? 
3. Kun je zelf een random cocktail suggestie bouwen of is het API afhankelijk?

## Lo-Fi schermen
<img src="https://github.com/user-attachments/assets/ae6bb559-dcc7-4546-9730-3dd9680a4fa9" width="300">

![WhatsApp Image 2025-03-06 at 15 28 22](https://github.com/user-attachments/assets/ae6bb559-dcc7-4546-9730-3dd9680a4fa9)
![WhatsApp Image 2025-03-06 at 15 28 34](https://github.com/user-attachments/assets/66e50169-6d66-48ca-9211-60cbd388e8a8)
![WhatsApp Image 2025-03-06 at 15 29 45](https://github.com/user-attachments/assets/67d9d4b5-4f75-4079-aa3b-d5d0bc0b6487)
![WhatsApp Image 2025-03-06 at 15 30 19](https://github.com/user-attachments/assets/fa8be1e7-1a1d-44f2-8217-0aa18077cd0d)
