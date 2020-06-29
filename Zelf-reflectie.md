## Samenwerking
Tijdens de minor heb ik veel kennis opgedaan, in een team of juist alleen. In het begin van de minor heb ik veel alleen gewerkt, wat mij goed af ging. Maar tijdens de meesterproef heb ik gekozen om in een team te werken met Giovanni. Nadat we waren ingedeeld bij Foxfit zagen we dat er maar 3 mensen bij Foxfit zaten. Toen hebben we ook besloten om met Lennart samen te werken. In eerste instantie hadden we de keuze gemaakt om overal issues aan te maken, maar later bleek dit niet meer nodig te zijn. Dit was vooral omdat de samenwerking fantastisch ging! Daarnaast hebben we de taken ook telkens goed verdeeld waardoor iedereen wist waar hij aan toe was. Zo heb ik een groot gedeelte van de documentatie geschreven, Lennart heeft een mooi dashboard gemaakt en Giovanni heeft bijvorbeeld een super grafiek ontworpen voor de kinderen.

We hadden gekozen om elk een eigen grafiek te maken zodat we elkaar niet in de weg zaten en om elk op een eigen branche te werken. Uiteindelijk hebben we al onze grafieken samengevoegd in een dashboard, en een kleine info pagina gemaakt. Ik ben super tevreden over het resultaat, ook al ging de samenwerking met de opdrachtgever soms wat minder.  

## Opdrachtgever
In het begin waren we erg blij met onze opdrachtgever, Annette gaf nuttige feedback en wist duidelijk wat ze wilde. Het was alleen misschien wel wat te duidelijk wat ze wilde, want uiteindelijk wilde we de grafieken uitgebreider en spannender maken. Helaas wat het uit haar eigen onderzoek gebleken dat alleen bar charts werkte voor de zorgverleners. Dit wilde wij voor de zekerheid testen met de zorgverleners, maar dat was helaas niet mogelijk i.v.m. dat de zorgverleners ademhalingsspecialisten zijn en het erg druk voor hen was met Corona. 

Uiteindelijk hebben wij wel een mooi product opgeleverd voor Annette, waar zij dan ook daadwerkelijk erg blij mee is. Ondanks dat de samenwerking af en toe wat stroef ging met de opdrachtgever. Laurens en Koop hebben ons erg geholpen wat betreft de samenwerking met de opdrachtgever en daar wil ik hun nog voor bedanken!

## Vakcriteria
### `WAFS`
WAFS is een groot onderdeel geweest in ons project, hierbij hebben wij geprobeerd rekening te houden met onderhoudbare code. Daarnaast hebben wij ook een eigen API opgezet zodat we makkelijk onze requests op de frontend konden afhandelen.

#### Criteria
- De code bevat geen syntaxfouten en is netjes opgemaakt
    - **HOE:** Linter en uitleg in de readme, zodat we allen dezelfde syntax gebruiken.
    - **WAAROM:** Zodat de code onderhoudbaar is door meerdere personen en bugs makkelijker te vinden zijn.
- Code is correct gescoped en opgedeeld in modules die overeen komen met het actor diagram
    - **HOE:** Van elke herbruikbare functie maken wij een module, hiermee voorkomen wij dubbele code. 
    - **WAAROM:** Hierdoor worden de requests kleiner en zal de pagina sneller opgehaald kunnen worden, daarnaast schrijven wij ook geen dubbele code.
- JSON data kan met een asynchrone request worden opgehaald uit een API
    - **HOE:** Via onze eigen gemaakte API, maken wij asynchrone requests om de data op te halen. Daarna kunnen wij die data gebruiken om de grafieken te renderen.
    - **WAAROM:** Normaal kon dit alleen met een SQL query gedaan worden, maar als je dit op de frontend doet gaat het een stuk slomer. Dit doen wij daarom op de server. Zodat het op de frontend alleen afgehandeld hoeft te worden met een fetch.
- JSON data kan, al dan niet met een micro library, client side in de HTML worden gerenderd.
    - **HOE:** Met D3 laden we de data in. Daarna word het ook gerendered met D3.
    - **WAAROM:** Dit gaat een stuk sneller op de client side dan op server-side.
- Routing & states kunnen, al dan niet met een micro library, worden gemanaged
    - **HOE:** Binnen het dashboard gebruiken wij een hashrouter om zo verschillende grafieken te laten zien.
    - **WAAROM:** Hierdoor hoeft de statische pagina niet steeds geserveerd te worden aan de client. Dit verbruikt minder data.


### `CSS to the rescue`
CSS TTR hebben wij proberen toe te passen bij de grafiek voor de kinderen, hier hebben wij planeten gestyled en een raket die een spoor achterlaat. Daarnaast hebben we het cascading gedeelte van css toegepast op het hele dashboard.
#### Criteria
- You can show that CSS can be used for more than just styling web pages.
    - **HOE:** CSS wordt voor meer toegepast in de grafiek voor de kinderen.
    - **WAAROM:** Dit geeft een betere ervaring voor de kinderen, waardoor zij het ook beter begrijpen.
- You can show that you can use the cascade, inheritance and specificity in your project
    - **HOE:** Wij gaan een standaard stylesheet gebruiken voor alle paginas, maar ook aparte stylesheets voor specifiekere projecten.
    - **WAAROM:** De code is hierdoor beter onderhoudbaar en bespaart veel tijd door minder code te schrijven
- Is interactivity enhanced within the given CSS scope?
    - **HOE:** Bij de grafieken voor de kinderen is het interactief.
    - **WAAROM:** Kinderen zullen doordat het interactief is de applicatie meer gaan exploreren, waardoor ze meer te weten komen over de data.

### `Browser-technologies`
Bij browser technologies ging het vooral om de core functionaliteit ontwikkelen van een use case, dit hebben wij gedaan door de case op te delen in 3 verschillende onderdelen en daarvan de core functionaliteit te vinden en uit te werken.
#### Criteria
- Student kan de core functionaliteit van een use case doorgronden
    - **HOE:** De core functionaliteit kunnen wij doorgronden, deze staat verder toegelicht in de debriefing.
    - **WAAROM:** Hierdoor zullen wij de core functionaliteit echt gaan uitwerken voor de opdrachtgever.
- Toegankelijkheid: De user experience is goed
- Readme: In de beschrijving van het project staat een probleemdefinitie, hoe het probleem is opgelost en een uitleg van de code.
    - **HOE:** Het probleem is verder uitgelicht in de debriefing, en daar staat ook in hoe wij dit gaan oplossen.
    - **WAAROM:** Doordat we het probleem toelichten, is het makkelijker om het probleem ook op te lossen, hier zijn we meer gefocust op.

### `Web-design`
Bij ons project hebben we eigenlijk 2 hele specifieke gebruikers, namelijk de kinderen met astma en de zorgverleners die de kinderen helpen.
#### Criteria
- Student laat zien hoe de Exclusive Design Principles zijn toegepast in het ontwerp.
    - **HOE:** Het dashboard dat is gebouwd specifiek voor de zorgverleners maken, zodat hun het snappen en de grafiek voor kinderen zo speels mogelijk maken, zodat we inspelen op de kinderen. 
    - **WAAROM:** Dit is zodat de zorgverleners het dashboard makkelijk kunnen gebruiken en het aan de kinderen kan laten zien.
- Readme: In de beschrijving van het project staat de opdracht uitgelegd, is het probleem duidelijk beschreven en hoe het probleem is opgelost.
- Er is een user scenario geschreven dat aansluit bij de identiteit van de test persoon.
    - **HOE:** Wij zullen een user scenario schrijven van zowel het kind als de zorgverlener.
    - **WAAROM:** Dit is om een beter beeld van het doel te krijgen.
- De student kan testresultaten toepassen om een ontwerp te verbeteren.
    - **HOE:** We hebben het zo ver het ging met Annette getest en besproken. Nu het lastig is om met de gespecialiseerde zorgverleners te testen is dit the next best thing. Zij heeft wel veel contact gehad met de zorgverleners en is goed op de hoogte van wat zij graag willen en hoe zij het product gaan gebruiken.

