# CI/CD
Een CI/CD-pipeline is een reeks geautomatiseerde stappen die softwareontwikkelaars helpt om nieuwe code snel, betrouwbaar en continu te integreren, testen en uit te rollen. Met Continuous Integration (CI) worden codewijzigingen automatisch geïntegreerd in de bestaande codebasis en getest om snel fouten op te sporen. Vervolgens zorgt Continuous Delivery (CD) ervoor dat de code klaarstaat voor productie. Deze aanpak maakt snellere releases mogelijk, minimaliseert fouten.

## Implementatie 
bij deze project word de pipeline in twee workflows gesplit eentje van de ci and eentje voor de cd. waarbij de ci kijkt naar de code zelf zoals testen en qualiteit en cd zorgt voor het deployeen van de code.

### CI
De **CI** (Continuous Integration) wordt als eerste uitgevoerd wanneer nieuwe code naar de `main` branch wordt gepusht (voor meer informatie over het gebruik van de repository, zie het stuk over GitHub). In de CI-pipeline worden eerst alle projecten afzonderlijk gebouwd en gecontroleerd met een linter.

Voor linting wordt **SuperLinter** gebruikt, waarmee je zelf kunt instellen welke kwaliteitsregels en standaarden de linter moet toepassen op dit project. In dit geval controleert de linter de codekwaliteit voor **Java** en **TypeScript**. Verder worden er beveiligingscontroles uitgevoerd om te zoeken naar mogelijke security-lekken, zoals per ongeluk achtergelaten gevoelige gegevens (bijvoorbeeld toegangssleutels).

Vervolgens worden alle tests uitgevoerd:
- **Unit Tests** om individuele functies te verifiëren.
- **Integratietests** om te controleren hoe verschillende onderdelen samenwerken.
- **End-to-End Tests** om te simuleren hoe de applicatie functioneert voor de eindgebruiker.

Tot slot worden de applicaties elk afzonderlijk gebouwd. Er zijn drie API's en een frontend, die allemaal onafhankelijk worden gebouwd.

### CD
In de **CD** (Continuous Deployment/Delivery) fase worden alle API's en de frontend-applicatie omgezet naar **Docker-images**. Deze images worden vervolgens geüpload naar **Docker Hub**, zodat ze makkelijk kunnen worden gedownload en uitgevoerd op elk gewenst apparaat. verder word met behulp van wactchtower de "latest" image opgehaald

![image](https://github.com/user-attachments/assets/2bc7b1ef-b6aa-4ca5-bd5a-7bebbf71aeda)

# branching strategy
Deze Git branching-strategie maakt gebruik van drie hoofdbranches: main, dev en feature branches. De main branch bevat altijd de meest stabiele en productieklaar code. De dev branch fungeert als testomgeving voor nieuwe ontwikkelingen, waarin code wordt samengebracht en getest op integratieproblemen. Ontwikkelaars creëren aparte feature branches voor elke user story, die afgeleid zijn van de dev branch. Nadat een feature is voltooid, wordt een pull request ingediend en na code review gemerged naar de dev branch. Na succesvolle tests in dev, wordt de code gemerged naar main en wordt een nieuwe versie gereleased. Deze aanpak garandeert een stabiele main branch en minimaliseert conflicten door te werken met afzonderlijke branches.

### Disclaimer
Voor dit project volg ik geen complexe branchingstrategie, omdat ik het overbodig vind. Het project wordt door slechts één persoon beheerd, en daarom kies ik voor een eenvoudige strategie met alleen twee hoofdbranches: dev en main. Het doel is om een stabiele versie van de code te behouden zonder te veel vertakkingen, aangezien ik de engine ontwikkel en verbeter. Meer gedetailleerde branching is voor dit specifieke geval niet nodig, omdat de veranderingen direct in de dev branch worden gedaan en pas gemerged naar main wanneer deze volledig getest en stabiel zijn.


# Docker
Alle Docker-images worden geüpload naar Docker Hub. Met behulp van Watchtower in mijn Docker Compose-configuratie wordt elke 24 uur gecontroleerd of er een nieuwere release beschikbaar is. Als dat het geval is, wordt de nieuwe versie gepulld en uitgevoerd. Verder staat mij MySql database ook in docker container. Hieronder zie je hoe de docker-compose.yml file is opgebouwd. v
![image](https://github.com/user-attachments/assets/7ae224c5-aa42-41ff-8dfb-cc40d59e7ee1)




