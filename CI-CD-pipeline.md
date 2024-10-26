# CI/CD
Een CI/CD-pipeline is een reeks geautomatiseerde stappen die softwareontwikkelaars helpt om nieuwe code snel, betrouwbaar en continu te integreren, testen en uit te rollen. Met Continuous Integration (CI) worden codewijzigingen automatisch geïntegreerd in de bestaande codebasis en getest om snel fouten op te sporen. Vervolgens zorgt Continuous Delivery (CD) ervoor dat de code klaarstaat voor productie. Deze aanpak maakt snellere releases mogelijk, minimaliseert fouten.

## CI/CD functies
1. **Code Builden**:
   - De code compileren om te controleren of er geen fouten zijn in de basisstructuur.
   - Artefacten (zoals `.jar`- of `.zip`-bestanden) maken die later naar productie kunnen worden gedeployed.

2. **Automatische Tests Uitvoeren**:
   - **Unit Tests**: Kleine stukjes code testen om er zeker van te zijn dat ze correct werken.
   - **Integratie- en Systeemtests**: Controleren of de code goed samenwerkt met andere componenten.
   - **End-to-End Tests**: Gebruikersscenario’s simuleren om te kijken of de applicatie werkt zoals verwacht.

3. **Code Analyseren en Quality Gates Instellen**:
   - Code-analyse tools (zoals SonarQube) gebruiken om de codekwaliteit te controleren, bijvoorbeeld op beveiligingslekken of inefficiënte code.
   - **Quality Gates** instellen die bepalen of de code voldoet aan bepaalde kwaliteitsnormen voordat deze verder mag in de pipeline.

4. **Deployen naar Test- en Stagingomgevingen**:
   - Automatisch naar een testomgeving deployen om nieuwe functies te testen.
   - Naar een stagingomgeving deployen, wat een kopie is van productie om de laatste tests te doen.

5. **Security Checks Uitvoeren**:
   - Tools gebruiken om te scannen op beveiligingslekken, kwetsbaarheden in libraries en afhankelijkheden, zoals Snyk of OWASP-tools.

6. **Database Migraties**:
   - Geautomatiseerde migraties uitvoeren om database-structuren aan te passen aan de nieuwe versie van de applicatie.

7. **Automatische Feedback naar Ontwikkelaars**:
   - Notificaties versturen (bijv. via Slack of e-mail) wanneer de build slaagt of faalt, zodat ontwikkelaars direct actie kunnen ondernemen.

## CI/CD implentatie 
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
In de **CD** (Continuous Deployment/Delivery) fase worden alle API's en de frontend-applicatie omgezet naar **Docker-images**. Deze images worden vervolgens geüpload naar **Docker Hub**, zodat ze makkelijk kunnen worden gedownload en uitgevoerd op elk gewenst apparaat.

![image](https://github.com/user-attachments/assets/d10374b9-6df9-4b84-8e85-cdfb859d4dc8)

# Conclusie
Met een goed ontworpen CI/CD-pipeline worden codewijzigingen efficiënt en betrouwbaar geïntegreerd, getest en uitgerold, wat de ontwikkelingscyclus versnelt en fouten in productie minimaliseert. De opdeling in afzonderlijke CI- en CD-workflows maakt het mogelijk om de codekwaliteit consistent te handhaven en snel te reageren op problemen zonder productie te onderbreken. Continuous Integration waarborgt dat de code altijd aan kwaliteitsstandaarden voldoet door middel van linting, geautomatiseerde tests en beveiligingschecks. Continuous Delivery/Deployment automatiseert het uitrollen naar omgevingen met Docker-images, wat de stabiliteit van releases in productie versterkt.


