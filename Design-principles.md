# Full Stack Applicatie
Een full stack applicatie omvat zowel de frontend (client-side) als de backend (server-side) componenten. Dit betekent dat de applicatie zowel de gebruikersinterface bevat waarmee gebruikers interacteren als de serverlogica en dataverwerking op de achtergrond. Een full stack ontwikkelaar werkt dus met zowel de technologieën voor de presentatie aan de voorkant als met de systemen en databases aan de achterkant.

![image](https://github.com/user-attachments/assets/449b1a54-4b10-4f3c-bb7e-e198e323c307)


# Frontend

### Vue.js
Voor de frontend van mijn project maak ik gebruik van **Vue.js** in combinatie met **TypeScript**, samen met andere pakketten zoals **Vue Router** en **Tailwind CSS** voor het ontwerp.

De reden dat ik voor Vue.js heb gekozen, is omdat ik nog nooit eerder met een JavaScript-framework heb gewerkt. Bij mijn onderzoek naar populaire frameworks stuitte ik op Vue.js, React en Angular. De meeste bronnen suggereren dat Vue.js eenvoudiger is om te leren dan React en Angular, dus heb ik daarvoor gekozen.

Met Vue.js kan ik alles realiseren wat nodig is voor mijn project. Voor de styling heb ik gekozen voor **Tailwind CSS**, omdat dit mij helpt om snel en efficiënt mooie, originele ontwerpen te maken. In tegenstelling tot **Bootstrap**, dat vaak gebruikmaakt van vooraf gemaakte ontwerpen, biedt Tailwind meer flexibiliteit terwijl het mijn workflow versnelt.

Voor het routeren binnen de website maak ik gebruik van **Vue Router**, omdat dit specifiek wordt aanbevolen voor Vue.js en goed wordt gedocumenteerd op de officiële website.

### TypeScript
Daarnaast heb ik **TypeScript** gekozen, omdat ik er in een eerder semester al kort mee had gewerkt. Dit project biedt de perfecte gelegenheid om mijn kennis ervan verder uit te breiden.

# Backend

## API's
De backend van de applicatie is opgedeeld in meerdere API's. Op dit moment zijn er drie actieve API's:

1. **Authentication API**
2. **Order API**
3. **Flight API**

![image](https://github.com/user-attachments/assets/84efcf1a-181a-47bb-a90e-53acfcfc17d3)


Elke API is verdeeld op basis van specifieke entiteiten binnen de applicatie, wat betekent dat elke API verantwoordelijk is voor een afgebakend deel van de functionaliteit. Deze modulariteit draagt bij aan de onderhoudbaarheid van de applicatie, doordat elke API onafhankelijk kan worden ontwikkeld en beheerd.

### Schaalbaarheid
Een belangrijk voordeel van het opsplitsen van de backend in meerdere API's is de verbeterde schaalbaarheid van de applicatie. Door deze aanpak kunnen beheerders de applicatie zowel **horizontaal** als **verticaal** schalen:

- **Horizontale schaalbaarheid**: Dit betekent dat API's kunnen worden gedistribueerd over meerdere servers. Door elke API op zijn eigen server te laten draaien, kan de belasting beter worden verdeeld. Als een bepaalde API, zoals de Order API, meer verkeer of resources nodig heeft, kan deze apart worden geschaald zonder dat dit invloed heeft op de andere API's.
  
- **Verticale schaalbaarheid**: Naast horizontaal schalen (meer servers), kunnen API's ook op individuele servers beter worden geoptimaliseerd. Bijvoorbeeld door servers met meer geheugen of verwerkingskracht toe te wijzen aan specifieke API's die intensiever gebruik maken van resources.

Een andere voordeel van het scheiden van API's is dat het kostenbesparend kan werken. In plaats van de volledige applicatie op een enkele krachtige server te draaien, kunnen de API's op verschillende, kleinere servers worden geplaatst. Dit maakt het mogelijk om alleen extra capaciteit toe te voegen aan de onderdelen van de applicatie die dit nodig hebben, wat kan resulteren in lagere hostingkosten.

Kortom, door de API's te verdelen op basis van entiteiten, wordt niet alleen de schaalbaarheid van de applicatie verbeterd, maar kunnen ook de kosten voor hosting beter worden beheerd.

## Java Spring Boot
Voor de backend maak ik gebruik van **Java Spring Boot**. Ik heb hiervoor gekozen omdat ik vorig jaar voornamelijk met C# heb gewerkt en nu mijn portfolio wil uitbreiden door nieuwe technologieën te verkennen. **Java** is een van de meest gebruikte programmeertalen, wat het een logische volgende stap maakt.

Mijn backend bestaat uit verschillende **API's**, die elk in aparte projecten zijn ondergebracht. Hierdoor kunnen ze onafhankelijk van elkaar draaien, zonder onderlinge afhankelijkheden of problemen. Voor meer details over de architectuur gebruik ik het **C4-model**, dat een grafische uitleg biedt over hoe de architectuur is opgebouwd.

### ORM
ORM in Spring Boot staat voor Object-Relational Mapping. Het is een techniek die helpt bij het omzetten van data tussen object-georiënteerde programmeertalen zoals Java en relationele databases zoals MySQL of PostgreSQL. In Spring Boot wordt ORM vaak gebruikt in combinatie met JPA (Java Persistence API) en Hibernate als de implementatie van JPA.

## N-Layer Architectuur
Mijn backend volgt een **3-lagen architectuur**, waarbij de applicatielogica is verdeeld over verschillende specifieke lagen:

1. **Presentation Layer**
   - De presentation layer verwijst naar de frontend van mijn applicatie. Hier vinden alle interacties met de gebruiker plaats en wordt data weergegeven. Dit is het deel van de applicatie dat de gebruiker ziet en waarmee hij werkt.

2. **Controller**
   - De controller fungeert als schakel tussen de presentation layer en de service laag. Het ontvangt verzoeken van de frontend en stuurt deze door naar de service laag voor verdere verwerking.

3. **Service**
   - In de service-laag bevindt zich de logica die nodig is voor de verwerking van data. Deze laag handelt bijvoorbeeld complexe berekeningen of businesslogica af. In mijn website wordt bijvoorbeeld de afstand tussen twee luchthavens berekend op basis van hun coördinaten.

4. **Repository**
   - De repository-laag is verantwoordelijk voor het ophalen en opslaan van data. Hier worden de verbindingen met de database beheerd en worden de gegevens opgeslagen of opgehaald om door de service laag verwerkt te worden.

![image](https://github.com/user-attachments/assets/65adeac6-927e-443d-82f1-db915b05d923)

# Database 
Voor de database maak ik gebruik van MySQL. Hieronder is het ontwerp van mijn database te zien. De database wordt gehost op mijn eigen laptop, dus het draait op localhost.

![image](https://github.com/user-attachments/assets/5785858a-2887-483f-a6eb-e6025bf18040)

# Externe API
Om actuele vluchtgegevens op te halen, moet ik gebruikmaken van een externe API. Hiervoor heb ik contact opgenomen met een bedrijf genaamd AviationStack en gevraagd of ik toegang mocht krijgen tot hun services voor een schoolopdracht. Ik kreeg toestemming van hen, maar tijdens het gebruik van hun API kwam ik helaas enkele nadelen tegen.

## Nadelen
1. De API kan alleen vluchtinformatie opvragen voor een periode van minimaal 7 dagen in de toekomst.
2. Het is niet mogelijk om direct op specifieke vluchten te zoeken. Om bijvoorbeeld een vlucht van Schiphol naar JFK te vinden, vraagt de API om alle vluchten op een bepaalde datum vanaf Schiphol op te halen. Vervolgens moet de applicatie zelf in deze lijst zoeken naar vluchten die naar JFK gaan.
3. De reactietijd van de API is vrij traag, met een gemiddelde responstijd van ongeveer 700 ms.

## Veiligheid 
In het C4-diagram is de externe API van Aviationstack verborgen achter een eigen API. Deze opzet voorkomt directe communicatie tussen de front-end en de externe API. Requests naar de externe API gaan via de eigen API, waarbij een persoonlijke API-sleutel wordt gebruikt. Omdat de service van Aviationstack betaald is en bepaalde limieten kent, blijft deze API-sleutel afgeschermd om te voorkomen dat onbevoegden er toegang toe hebben.

![image](https://github.com/user-attachments/assets/52fbe178-4da3-4045-929f-ae598fb5b476)
 
voor meer info over [aviationstack](https://aviationstack.com/)



# Communication

## Communication protocols 
Voor de live vluchtupdatepagina van AirFontys word er een andere Communication protocols gebruikt, waarbij in plaats van traditionele REST API-aanroepen gebruik wordt gemaakt van websockets.

### Websockets
Websockets bieden een persistente, tweerichtingsverbinding tussen client en server, waardoor beide partijen continu en in real-time gegevens kunnen uitwisselen zonder telkens een nieuwe verbinding op te zetten. Dit protocol werkt anders dan het gebruikelijke HTTP, waarbij voor elk verzoek een nieuwe verbinding wordt geopend. Met websockets blijft de verbinding na de initiële handshake open, wat zorgt voor lage latentie en vermindert de netwerkbelasting aanzienlijk. Zo kunnen vluchtwijzigingen direct naar de front-end worden gepusht zonder dat de gebruiker de pagina hoeft te vernieuwen. Deze aanpak maakt het systeem responsiever en verlaagt de wachttijd voor gebruikers.

Hieronder is een visuele representatie van de communicatie van de web socket voor flight tracking.

![image](https://github.com/user-attachments/assets/1be0f7d4-bdda-4e8f-bb40-739a3351dc97)


## Asynchronous communication
Gebruik van @Scheduled en asynchrone verwerking
In de back-end wordt Spring Boot's @Scheduled-annotatie gebruikt om op vaste tijdstippen gegevens op te halen. Deze taakuitvoering verloopt asynchroon: door de taken in aparte threads uit te voeren, blijft de applicatie responsief en wordt de hoofd thread niet geblokkeerd. Asynchrone verwerking zorgt ervoor dat AirFontys schaalbaar blijft en meerdere gebruikers tegelijk kan bedienen. Zodra nieuwe vluchtgegevens binnenkomen, worden deze via de openstaande websocket-verbinding direct naar de front-end gepusht.

![image](https://github.com/user-attachments/assets/105e7991-13a3-4816-9b24-8443962a0ed6)











