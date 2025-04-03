
# Week 3
Aan het begin van de derde week vormden we ons team en besloot iedereen of hij/zij verder wilde gaan met Back-End of Front-End.
Vervolgens brainstormden we over ons projectidee en overwogen we drie opties. We kozen ervoor om een app te ontwikkelen voor cocktailrecepten. Daarna gingen we op zoek naar een geschikte API voor de app, maar we konden geen volledig gratis optie vinden, dus besloten we er een te kopen.

Ondertussen was ik individueel bezig mijn kennis van JavaScript te verbeteren. Ik heb nog steeds moeite met JavaScript en heb het gevoel dat ik tekortschiet, dus ben ik begonnen met het bekijken van video's over loops om mijn begrip te versterken.



## **Na feedback 28 februari**

Helaas kon ik niet aanwezig zijn bij de feedbacksessie door een roosterconflict. Mijn teamleden hebben me echter op de hoogte gebracht van de belangrijkste punten die werden genoemd. Ik ben toen op zoek gegaan naar nieuwe ideeën om ons project te verbeteren en het te onderscheiden van andere soortgelijke toepassingen:

-Cocktailcreatie: De gebruiker kan zijn eigen cocktail maken (eigen recept) en deze publiceren in de app. Deze titel verschijnt op de homepage en is te vinden in de minibar.

-Boodschappenlijst
Ik het overzicht pagina van de cocktail, er is een lijst met ingrediënten en in welke supermarkt het te vinden is, met de mogelijkheid om direct te bestellen en te betalen.


-Filteren op basis van smaakprofiel:
Soorten zijn gefilterd op smaak (zoet, zuur, bitter).

-Verras me"-knop: 
De app kiest willekeurig een cocktail

-Interactieve Timer: 
Voor shaken, roeren, of infusies (bijv. 30 seconden schudden).

-Beoordelen & Reacties: 
Gebruikers kunnen hun cocktails beoordelen en tips achterlaten
## **Lo-fi schermen**
De toevoegingen die ik aan low-fi schets heb gemaakt:
-Gebruiker kan zijn eigen beschrijving toevoegen.
-Beoordeling en rating voor elk geprobeerd recept.

![WhatsApp Image 2025-03-03 at 12 16 25](https://github.com/user-attachments/assets/be0ac081-076a-4b19-b7aa-cb0a32b4a191)


# week 4 

## **Visuele ontwerpen**
Tijdens de vierde week nam ik de taak op me om te ontwerpen in Figma. We verzamelden alle low-fi schetsen die we hadden gemaakt, identificeerden de belangrijkste functies die we hadden gekozen en testten deze met verschillende gebruikers.
Daarna werkte ik het low-fi ontwerp uit dat we samen hadden bedacht. We wilden dit in Figma ontwerpen omdat het ons de mogelijkheid gaf om te zien hoe de elementen samen zouden komen, hoe de ruimtes eruit zouden zien en hoe de pagina’s konden worden ingedeeld.

Daarnaast maakten we ook een inspiration wall. Door screenshots van andere cocktail-apps te verzamelen, kregen we een beter inzicht in welke ontwerpen en functies goed werken. Dit hielp ons bij het bepalen van de stijl en functionaliteiten die we in onze eigen app wilden toepassen.

## **Verdiepen**
Een van de oefeningen in de eerste les van week vier ging over de loading state. Ik paste toe wat ik in deze oefening had geleerd door gegevens op te halen van de Pokémon-website. Hierbij probeerde ik opnieuw gegevens van de ene functie naar de andere door te geven.
![image](https://github.com/user-attachments/assets/b0c36943-868c-4aa0-bba4-67943294c234)

## **Vragen aan docenten**
1-Op de receptpagina hebben we een share-icoon toegevoegd om het recept te delen, maar hoe werkt dat precies? Is het de HTTP-link die gedeeld wordt?
2-Hoe worden de gegevens opgehaald wanneer de gebruiker zijn eigen recept maakt?


## **Na Feedback 7 maart**
Over het algemeen was de feedback bemoedigend en motiveerde deze om verder te gaan. Er zijn enkele wijzigingen in het ontwerp doorgevoerd, die ik in de volgende les zal implementeren.

Tijdens de feedback vroeg ik hoe het delen van een recept het beste kan worden aangepakt. Is het idee dat bij het klikken op het deelpictogram de link automatisch wordt gekopieerd? Of moeten er meteen suggesties verschijnen voor contacten en beschikbare deelopties?

Het antwoord was dat dit kan worden gerealiseerd via:

-Parameters
-Domein
-ID
Of door een dynamische URL te genereren met requireparameters.
De term die ik verder kan onderzoeken is: "require parameters URL".

# week 5
Aan het begin van de vijfde week heb ik gewerkt aan een semi-high-fi versie. Vooral voor de inlogpagina's.
![image](https://github.com/user-attachments/assets/7189a0e8-97b8-4457-add6-f9b18941ce66)

Daarna ben ik begonnen met de startpagina. Tot nu toe heb ik de navigatiebalk afgemaakt. Het kostte me veel tijd om de gebogen vorm onder de downloadknop voor recepten te krijgen. Ik heb gezocht naar vergelijkbare posities en het hielp niet, uiteindelijk heb ik besloten om de svg in vectoren te tekenen, het in de code te laden en het een achtergrondkleur te geven.
Maar er trad een fout op tijdens het uploaden van de lokale code naar github. 
Ik heb al een afbeelding van hoe de homepagina er nu uitziet.

![image](https://github.com/user-attachments/assets/72a0c3ac-8358-40f5-9109-b9bdefabc231)

![image](https://github.com/user-attachments/assets/55cfb4f8-8954-47f8-8789-69d9a21cea48)


## **Na Feedback**
-In het begin is het een goed idee om foto's te maken van elk stadium of elke ontwikkeling, zodat wanneer de presentatie wordt gemaakt, het duidelijker is voor het publiek.
-Als de server draait, controleer dan of de grootte of vorm van de knop Recept toevoegen geschikt is of moet worden aangepast.
-Het is goed om de kleuren en hun consistentie te heroverwegen, vooral met betrekking tot de pictogrammen en de kleur van de navigatiebalk.
-Ik heb de root gebruikt, dus het is een goed idee om deze te hergebruiken voor alle elementen, zodat wanneer ik ze wil veranderen, dit voor allemaal geldt.

# week 6
Ik was op zoek naar oplossingen voor de navigatiebalk. 
Ik heb ervoor gekozen om een transparante achtergrond te maken voor de actieve pagina. Op die manier krijg ik een gebogen achtergrond. Ik heb achtergronf-img toegevoegd voor elke li. Met Border Radius van 50% kreeg ik ook een holle en transparante achtergrond. Maar het uiteindelijke uiterlijk was niet bevredigend genoeg.
![Schermafbeelding 2025-03-18 132206](https://github.com/user-attachments/assets/73e19dfd-554d-4dda-8a4d-81515ace8a28)



Daarna heb ik het idee van een gebogen achtergrond voor elke Li opgegeven. In plaats daarvan krijgt elke actieve pagina een achtergrond en een verandering in hoogte door transform op de y.
![Schermafbeelding 2025-03-23 235811](https://github.com/user-attachments/assets/fd960013-146e-44fe-be2b-7245dc9d5929)

Om ervoor te zorgen dat de actieve pagina in de navigatiebalk een achtergrond krijgt, heb ik de volgende voorwaarde toegevoegd aan header.ejs :
![image](https://github.com/user-attachments/assets/9d0e95fb-a203-4315-a127-93ff4154a89e)

![image](https://github.com/user-attachments/assets/21a696ed-58f1-419f-b093-90c8164c5077)

Profile pagina:
![image](https://github.com/user-attachments/assets/927b72a4-ab2a-41de-b121-67b85cb5ae08)
![image](https://github.com/user-attachments/assets/3215b528-7a27-41dc-9e55-d14f30a3e566)
![image](https://github.com/user-attachments/assets/74311645-3bc3-46a9-8843-c43295e58d5f)
## **Na Feedback**
-Er is nog een keer besproken over de contrast van de navbar, het uitendelijk kleuren die de team meer heeft gestemt is de volgende:
![image](https://github.com/user-attachments/assets/019d2d64-f219-4acd-9efb-2d9702e82bc9)
-Ik had ook opmerkingen over de vorm van de ul buttons inde profile pagina, het was niet duielijk voor bijna iederen welke is de gedrukte knop:
![426046231-fd960013-146e-44fe-be2b-7245dc9d5929](https://github.com/user-attachments/assets/e622b013-709c-40c1-b859-dda7dddd85c3)

Sowieso het is niet de einde resultaat, dus het wordt hier nog een keer gekeken en aanpassen. 

# week 7
De zevende week en na de feedbacksessie spraken Alyaman en ik af dat hij het backend-gedeelte van de profielpagina zou overnemen en ik de stijlen zou aanpassen. Helaas viel mijn moeder en brak haar knie, dus ik moest veel tijd besteden aan haar verzorging (het is belangrijk om te vermelden dat ik bij mijn ouders woon, mijn ouders spreken geen Nederlands dus het was moeilijk om zorghulp te vragen voor haar te zorgen). Helaas had ik in week 7 niet veel tijd om aan mijn opdrachten te werken, maar daarna kon ik er echt aan beginnen. Dingen waar ik aan moest werken waren:
1-zoekfunctie
2-sorteren
3-profiel-pagina/stijlen
4-profiel-pagina/instellingen functies.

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
Ik heb geprobeerd de naam door te geven, maar dat werkte niet en het bleef een lege waarde teruggeven.
Omdat er geen waarde werd teruggegeven, ik wist niet hoe ik verder moest gaan en kon ik bijvoorbeeld niet elke cocktail de juiste beoordeling geven.
Als gevolg daarvan kon ik het niet toevoegen aan de lijst en het gebruiken in script voor sortering.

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
