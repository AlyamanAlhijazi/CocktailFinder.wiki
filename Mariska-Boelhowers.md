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

ik heb verder gewerkt aan de filter functie deze week en ik heb hierbij heel veel geprototyped. 
veel delen van de functies heb ik meerdere keren opnieuw geschreven of aangepast om het beter/ efficiënter te maken.
uiteindelijk is het me gelukt om deze functie werkent te krijgen maar toen wat er een beetje een probleem met hoe ik de cocktails opvroeg.
omdat ik de cocktails opvroeg met al 1 van de filters in de link naar de API kreeg in niet alle info per cocktail maar alleen de id, naam een foto. om de rest van de filters toe te passen moest ik wel alle info hebben van de cocktail. om de rest van de info te krijgen moest ik over de array met de cocktails heen loopen en voor elke cocktail de info opvragen uit de API met t id. Dit werkte wel maar hierdoor kon ik maar een beperkt aantal cocktails ophalen omdat de API maar 60 requests elke 10 seconden accepteert. ik wou dus een mannier om minder requests te doen omdat als je er te veel opvraagt je een error krijgt en de server afsloot. ik heb gekeken welke opties in hierin had en kwam tot de conclusie dat ik de meeste cocktails(met alle info over die cocktails) op kon vragen doormiddel van search.php?f= .
dit haalt alle cocktails op die beginnen met de letter die je in de link invult. dus ik heb mijn code aangepast zodat het eerst alle cocktails ophaalt en vervolgens pas filters toepast. dit werkte goed en veroorzaakte geen errors met dat ik te veel requests deed dus heb ik de rest van mijn code aangepast zodat de filters weer goed werkte. de uiteindelijke functie voor het filteren staat in de gezamelijke wiki. 

het was vrij vervelend om met deze api te werken omdat de opties ermee heel beperkt waren. volgende keer zal ik een betere api zoeken waar ik meer opties heb.

# week 7
ik heb in week 7 vooral gewerkt aan het toevoegen van reviews aan de API cocktails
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

# week 8
ik heb in week 8 vooral gewerkt aan de functie om API cocktails in je favoriten te kunnen zetten.
ik heb het in het begin een beetje hetzelfde aangpakt als de reviews. door weer 2 opties hebben als action voor de form en dus ook weer 2 routes .

<img width="695" alt="Screenshot 2025-04-03 at 19 08 17" src="https://github.com/user-attachments/assets/e5e0b842-af72-429b-9c4f-1732860166e5" />
<img width="548" alt="Screenshot 2025-04-03 at 19 08 59" src="https://github.com/user-attachments/assets/7a6b3d95-29b6-41d0-b985-ef60a8665bf4" />

ik heb het opslaan van de cocktail in de favorieten dus ook weer in een aparte functie gezet zodat ik niet onnodig code herhaal.
als de cocktail uit de API komt dan voer ik eerst de functie uit om deze in de database te zetten.

daarna wordt de functie favorite uitgevoert

<img width="807" alt="Screenshot 2025-04-03 at 19 09 20" src="https://github.com/user-attachments/assets/c4fd8758-a318-4833-b6ff-b4b8db0812dd" />


het grootste deel van deze functie bestond al voordat ik er aan gewerkt had maar mijn doel was het om hier wat dingen aan toe te voegen om er voor te zorgen dat de API cocktails die in de database gezet waren ook opgeslagen konden worden

het is niet gelukt om dit te doen

het probleem met dingen opslaan in de favorieten was de ref naar userCocktails. ik heb geprobeert om hier wat te dien met refPath maar kon er niet uitkomen.

<img width="669" alt="Screenshot 2025-04-03 at 19 28 44" src="https://github.com/user-attachments/assets/8360355b-559a-45d5-b7d5-19352f474477" />

daarna heb ik geprobeert een extra array te maken om het in op te slaan maar toen lukte het me niet om bij de populate functies beide arrays aan te roepen

<img width="674" alt="Screenshot 2025-04-03 at 19 30 34" src="https://github.com/user-attachments/assets/3f6ea873-48fd-4284-a564-0c1a005a4cd5" />

ook ging het geloof ik fout met de id van de API cocktails omdat deze een cijfer waren en een object id moesten zijn. Ik heb verschillende dingen geprobeert om het om te zetten van cijfer naar object id maar het is niet gelukt
