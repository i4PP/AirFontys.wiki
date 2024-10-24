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
bij performance is de doel om testen of de reactie tijd van de backend en de forntend accaptable is voor scope van de functie en eisen te leggen om de applictaie meer gebruik vriendelijk te maken 

# Veiligheid
# Onderhoudbaarheid
# Risicomanagement
# Gebruikerservaring (UX)

