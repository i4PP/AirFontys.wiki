# Introductie 

### Kwaliteitsplan 
Het doel van dit kwaliteitsplan is om de kwaliteitsdoelstellingen, standaarden, processen en verantwoordelijkheden te schetsen die ervoor zorgen dat de applicatie succesvol wordt geleverd.

### Scope 
Dit kwaliteitsplan dekt alle aspecten van de applicatie, inclusief functionele vereisten, niet-functionele vereisten, prestaties, beveiliging en bruikbaarheid. Het geldt voor alle fasen van het project, van ontwerp en ontwikkeling tot testen, release en onderhoud.

# Doelstellingen
De doelstellingen van dit kwaliteitsplan zijn:

1. **Functionaliteit**  
   De applicatie moet voldoen aan alle functionele vereisten zoals gespecificeerd.

2. **Performance**  
   De applicatie moet efficiënt presteren, met minimale vertraging en snelle reacties op gebruikersacties.

3. **Veiligheid**  
   Het naleven van industriestandaarden en best practices op het gebied van softwareontwikkeling, inclusief codering, testen en beveiliging.

4. **Onderhoudbaarheid**  
   De code en architectuur moeten eenvoudig aanpasbaar en uitbreidbaar zijn voor toekomstig onderhoud en goed leesbaar is 

5. **Risicomanagement**  
   Het identificeren van mogelijke risico's van de applicatie.

6. **Gebruikerservaring (UX)**  
   De applicatie moet intuïtief en gebruiksvriendelijk zijn, met een focus op de behoeften en verwachtingen van de gebruikers.

# Functionaliteit
## Intro 
In dit document wordt getest of alle geïmplementeerde functionaliteit correct werkt en voldoet aan de gestelde standaarden. Voor het valideren van de functionaliteit wordt gebruik gemaakt van de Test Pyramid methodiek, zoals beschreven in dit [artikel van Martin Fowler](https://martinfowler.com/articles/practical-test-pyramid.html). Deze methodiek stelt dat het merendeel van de tests zich moet richten op unit tests, gevolgd door integratietests en ten slotte een klein aantal end-to-end tests.
## Methode
### Unit test
#### Doel
Unit tests worden gebruikt om individuele onderdelen van de code, zoals methodes of functies, te testen. Het doel is om te controleren of deze onderdelen naar verwachting functioneren, gegeven een specifieke input, en de juiste output teruggeven.

Unit tests zijn vooral nuttig voor het isoleren van logica en worden vaak gecombineerd met een mock database om bijvoorbeeld methodes die afhankelijk zijn van databasegegevens in isolatie te testen.
#### Impletataie 
Unit tests worden in een apart gedeelte van het project geschreven. Bij elke push naar de repository worden deze tests automatisch uitgevoerd binnen de CI-pipeline (Continuous Integration). Als alle tests slagen, kan de repository worden bijgewerkt. Dit garandeert dat alleen geteste en werkende code naar de repository wordt gepusht.
#### Tools 
* Frontend: Voor frontend testing wordt gebruik gemaakt van Vitest, een snel en betrouwbaar framework voor het uitvoeren van unit tests in frontend projecten.
* Backend: In Spring Boot worden unit tests uitgevoerd met behulp van JUnit voor het schrijven van tests en Mockito om afhankelijkheden zoals databases of services te mocken.

### Integratietests
#### Doel
integratie testen verifiëren dat aprate onderdelen van een applicatie correct samenwerken, denk aan een database en/of een externe api. maar intergratie testen kunnen ook gebruikt worden om te kijken of interne onderdelen correct werken. bijvoorld aan een communcatie tussen twee van api binnen de applicatie. en backend en forntend
#### Impletataie 
Integratietests worden meestal uitgevoerd nadat de unit tests succesvol zijn doorlopen. Deze tests worden geschreven in een afzonderlijke directory binnen het project en maken gebruik van werkelijke systemen (zoals databases of services) in plaats van mocks, om de echte integratie te valideren. Wanneer nieuwe code wordt gepusht, worden deze tests ook automatisch uitgevoerd in de CI-pipeline.
#### Tools 
* Frontend: Voor frontend testing wordt gebruik gemaakt van Vitest, een snel en betrouwbaar framework voor het uitvoeren van unit tests in frontend projecten.
* Backend: Voor de backend maakt Spring Boot gebruik van JUnit voor het schrijven van integratietests. Voor de interactie met databases of externe services wordt gebruikgemaakt van echte resources, of Docker-containers die bijvoorbeeld databases simuleren.

### End-to-end tests
#### Doel
End-to-end (E2E) tests worden uitgevoerd om het gehele systeem, van begin tot eind, te testen in een productie-achtige omgeving. Het doel is om te valideren of de applicatie als geheel correct functioneert, inclusief de samenwerking tussen alle onderdelen, zoals frontend, backend, en externe systemen.

#### Implementatie
E2E-tests worden minder frequent uitgevoerd dan unit en integratietests, vanwege hun intensieve aard. Ze worden vaak geschreven met behulp van tools zoals Cypress of Selenium voor webapplicaties, waarbij gebruikersinteracties gesimuleerd worden. Deze tests worden doorgaans uitgevoerd in een staging-omgeving voordat nieuwe code naar productie gaat.

#### Tools
**Frontend & Backend**: Cypress wordt gebruikt voor het uitvoeren van end-to-end tests. Deze tool kan gebruikersscenario’s doorlopen van frontend tot backend, inclusief interacties met externe API's en services.


# Performance

## Intro
Bij performance testing is het doel om te testen of de reactietijd van de backend en de frontend acceptabel is voor de scope van de functionaliteit. Dit helpt bij het vaststellen van eisen om de applicatie gebruiksvriendelijker te maken.

## Methods

### Load testing
#### Doel
Bij load testing wordt gekeken naar de reactietijd van een API-endpoint. Hierbij wordt geëvalueerd of de reactie binnen de verwachte tijd ligt, om ervoor te zorgen dat de applicatie bruikbaar is voor de eindgebruiker.

#### Implementatie
- Het uitvoeren van load tests gebeurt door een bepaald aantal verzoeken naar de server te sturen binnen een specifieke tijdsperiode, en het meten van de responsietijden onder verschillende belastingniveaus.
- Dit helpt om te zien hoe de applicatie presteert onder normale en verhoogde belasting, en om bottlenecks te identificeren.

#### Tools
- **K6**: Voor stress- en load testing van de applicatie.

#### Stress testing
Stress testing onderzoekt hoe de applicatie presteert onder extreme omstandigheden, waarbij de belasting veel hoger is dan normaal. Het doel is om te bepalen op welk punt de applicatie faalt en hoe het systeem zich herstelt. Dit type test is bedoeld om de maximale capaciteit van de applicatie te achterhalen.


#### Endurance testing
Endurance testing (ook wel soak testing genoemd) beoordeelt hoe een systeem presteert over een langere tijdsperiode onder een constante belasting. Hiermee wordt onderzocht of er prestatieverslechteringen optreden naarmate de tijd vordert, zoals geheugenlekken of degradatie van responsietijden.

# Veiligheid
### Veiligheid

Bij de beveiliging van de applicatie richten we ons op het naleven van de [OWASP Top 10](https://owasp.org/www-project-top-ten/) standaarden, wat de meest kritieke beveiligingsrisico's voor webapplicaties behandelt. Door ons te richten op deze standaarden, zorgen we ervoor dat de applicatie beschermd is tegen de meest voorkomende en gevaarlijke bedreigingen. 

#### OWASP Top 10
De OWASP Top 10 is een lijst van de tien meest voorkomende beveiligingsproblemen in webapplicaties, waaronder zaken zoals:

1. **Injection Attacks** (bijv. SQL-injectie): Bescherming tegen het injecteren van kwaadaardige code via invoervelden.
2. **Broken Authentication**: Beveiliging van loginmechanismen om ervoor te zorgen dat onbevoegden geen toegang krijgen.
3. **Sensitive Data Exposure**: Het versleutelen van gevoelige gegevens om te voorkomen dat deze worden blootgesteld aan aanvallers.
4. **Security Misconfigurations**: Correcte configuratie van beveiligingsinstellingen om kwetsbaarheden te minimaliseren.
5. **Broken Access Control**: Garanderen dat gebruikers alleen toegang hebben tot de gegevens en functies die ze mogen zien.

Door periodiek beveiligingstests uit te voeren en regelmatig te controleren op de kwetsbaarheden in de OWASP Top 10, zorgen we ervoor dat de applicatie bestand is tegen de meest voorkomende aanvallen.

#### Beveiliging van afhankelijkheden
Om ervoor te zorgen dat de gebruikte libraries en frameworks geen kwetsbaarheden introduceren, houden we onze afhankelijkheden up-to-date. In onze **GitHub repository** wordt automatisch gecontroleerd op kwetsbaarheden in de afhankelijkheden met behulp van tools zoals **Dependabot**. Deze tool waarschuwt ons voor bekende beveiligingslekken en stelt updates voor om de beveiliging te waarborgen.

Door regelmatig de afhankelijkheden te evalueren en te updaten, minimaliseren we het risico dat verouderde of onveilige libraries kwetsbaarheden in de applicatie introduceren.


# Onderhoudbaarheid

Bij het waarborgen van de onderhoudbaarheid van de applicatie wordt rekening gehouden met best practices voor **Spring Boot**, **Java**, en **TypeScript**. Dit omvat het toepassen van ontwerpprincipes die de code leesbaar, aanpasbaar en uitbreidbaar maken voor toekomstig onderhoud.

### Best Practices
- **Codeorganisatie**: De applicatie wordt gestructureerd volgens gangbare conventies, waardoor de code eenvoudig te navigeren is.
- **Consistentie in naamgeving**: Er wordt een consistente naamgevingsconventie gevolgd voor klassen, methoden en variabelen, wat de leesbaarheid van de code vergemakkelijkt.

### Linting
Om de kwaliteit en consistentie van de code te waarborgen, wordt gebruikgemaakt van **linters**. Deze tools helpen ons om:
- **Code-stijl**: Te controleren of de code voldoet aan de afgesproken opmaak- en stijlrichtlijnen.
- **Methode lengte**: De lengte van de methoden te controleren, zodat deze niet te lang worden en de leesbaarheid behouden blijft.

### API Documentatie

Voor de documentatie van de API gebruiken we **Swagger**. Swagger biedt een gebruiksvriendelijke interface om onze API's te documenteren, waardoor het voor ontwikkelaars eenvoudig wordt om de beschikbare eindpunten te begrijpen en te gebruiken. Met Swagger kunnen we de volgende functionaliteiten aanbieden:

- **Specifieke Informatie**: Voor elk eindpunt wordt informatie verstrekt over de vereiste parameters, responstypen en eventuele foutmeldingen.
- **Automatische Generatie**: Swagger genereert automatisch documentatie op basis van de annotaties in de code, waardoor het up-to-date blijft met de laatste wijzigingen.

#### Integratie

Swagger kan eenvoudig worden geïntegreerd in onze **Spring Boot**-applicatie door de juiste dependencies toe te voegen en de configuratie correct in te stellen. Dit stelt ons in staat om de API-documentatie toegankelijk te maken via een specifieke URL, zoals `/swagger-ui.html`.

### Wiki voor het Project

Daarnaast is er een **wiki** opgezet voor het hele project. Deze wiki biedt een centrale plaats voor documentatie en informatie over verschillende aspecten van de applicatie.

Door deze best practices, linting-tools, Swagger voor API-documentatie en een wiki voor projectinformatie toe te passen, minimaliseren we technische schulden en zorgen we ervoor dat de applicatie eenvoudig kan worden onderhouden en uitgebreid.
# Risicomanagement

In deze sectie beschrijven we het risicomanagementproces voor de applicatie, waarbij we ons richten op het identificeren van zwakke punten en het formuleren van actieplannen om deze aan te pakken. Door een gestructureerde aanpak te hanteren, kunnen we ervoor zorgen dat risico's effectief worden beheerd en dat de applicatie betrouwbaar en veilig blijft.

## Identificatie van Risico's

We beginnen met het identificeren van mogelijke risico's die de werking en beveiliging van de applicatie kunnen beïnvloeden. zoals:
- **Technische Risico's**: Problemen met technologieën of afhankelijkheden die de prestaties of functionaliteit van de applicatie kunnen beïnvloeden.
- **Beveiligingsrisico's**: Kwetsbaarheden die kunnen leiden tot datalekken, ongeautoriseerde toegang of andere beveiligingsincidenten.

### Zwakke Punten in het Programma
Voor elk geïdentificeerd risico documenteren we de specifieke zwakke punten in de applicatie en beoordelen we de impact en waarschijnlijkheid van elk risico.

Door dit gestructureerde risicomanagementproces kunnen we de kwaliteit en betrouwbaarheid van de applicatie waarborgen, terwijl we tegelijkertijd de impact van mogelijke risico's minimaliseren.

# Gebruikerservaring (UX)

Bij het verbeteren van de gebruikerservaring (UX) word er gekeken naar het verzamelen en verwerken van feedback van gebruikers. Dit zorgt ervoor dat de applicatie effectief en gebruiksvriendelijk is.

## Feedbackverwerking
Gebruikersonderzoeken: Voer regelmatig gebruikersonderzoeken uit om inzicht te krijgen in de gebruikerservaring. Verzamel feedback om continue verbeteringen door te voeren en de applicatie af te stemmen op de behoeften van de gebruikers.
  




