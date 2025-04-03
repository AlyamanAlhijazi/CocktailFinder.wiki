Dit is de product biografie van Mariska :)

# week 3 & 4

ik ben best wel ziek geweest dus heb helaas niet echt iets kunnen doen. 
Ik zal mijn best doen dit goed te maken door mijn achterstand zo snel mogelijk in te halen en hopelijk niks meer te missen.

# week 5

ik ben deze week bezig geweest met uitzoeken hoe we de data uit de API ophalen en hoe we deze data dan vervolgens op het scherm kunnen krijgen. dit heb ik eerst geprobeerd met gewoon alleen de populaire cocktails en dat is uiteindelijk gelukt met deze code 

<img width="400" alt="Screenshot 2025-03-17 at 09 27 34" src="https://github.com/user-attachments/assets/56fa2683-a2dd-4b99-997b-56c825d6a928" />
<img width="500" alt="Screenshot 2025-03-17 at 09 28 02" src="https://github.com/user-attachments/assets/960ff84f-4eea-4221-aadb-e66762f6a3a7" />

vervolgens ben ik gaan kijken of ik de code zo aan kan passen dat we hetzelfde stukje code kunnen hergebruiken voor verschillende filters.
eerst heb ik gekeken wat alle opties voor het filteren zijn en of je meerdere filters tegelijk kan toepassen binnen de API.
opties filteren: ingredient(en) , alcoholisch , categorie , glas
ook kunnen we populaire, random of niewste cocktails zoeken

het is mij niet gelukt om meerdere filters direct in de link van de API op te nemen dus ben ik bezig met wat functies maken om zelf de data die opgehaald wordt te kunnen filteren. ik weet alleen niet of dit de beste manier is om dit op te lossen

# week 6

ik heb code geschreven voor de filter functie in de server.js
ik heb hiervoor dus een flinke omweg moeten nemen omdat ik niet direct in de API link kan filteren.
ik haal de coctails op met de aangegeven ingredienten en al is er niet gefiltert op ingredienten dan haal ik coctails op gebaseert op hoe er gefilterd is op alcaholisch of niet. 
de lijst die ik terug krijg uit de api heeft niet alle info voor de cocktail dus moet ik elke coctail vervolgens nog individueel opvragen uit de api om meer filters te kunnen toepassen (ik wil hier een andere manier voor vinden omdat dit niet efficient is en ik maximaal 60 dingen kan opvragen elke 10 seconden dus ik lang niet alle cocktails op kan vragen hierdoor)
vervolgens filter ik de lijst met cocktails op de andere opties en gooi ik de dingen die dus niet overeen komen met de filters de lijst weer uit.

ik heb ook een view gemaakt met een form om de filters toe te kunnen pasen maar de javascript wil niet verbinden dus het is me nog niet gelukt om dit form te koppelen aan de code voor het filter


<img width="986" alt="Screenshot 2025-03-24 at 11 07 23" src="https://github.com/user-attachments/assets/be03f3a6-bad5-4a72-b1a3-2e8fa982c2be" />

het is uiteindelijk gelukt om dit te fixen (de defer werkten niet helemaal goed toen de link naar t script in de head stond dus dat heb ik daar weg gehaald en onder in de body gezet)

ik heb 
