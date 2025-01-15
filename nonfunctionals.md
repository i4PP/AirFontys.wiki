# Introductie

Elke applicatie heeft niet-functionele requirements, zoals veiligheid, snelheid, en efficiëntie. Deze vereisten zijn vaak minder concreet dan functionele requirements en vereisen een zorgvuldige benadering. Verschillende interpretaties van termen zoals 'veilig' en 'snel' kunnen leiden tot misverstanden, waardoor een duidelijke definitie essentieel is.

# Niet-functionele requirements voor Fontys Air

Voor Fontys Air zijn snelheid en veiligheid de belangrijkste niet-functionele requirements. Het is cruciaal om deze eisen helder te definiëren om ervoor te zorgen dat de applicatie voldoet aan de verwachtingen van zowel gebruikers als de opdrachtgever.

## Snelheid

Snelheid is een cruciale factor in de gebruikerservaring van een applicatie zoals Fontys Air. Het is belangrijk dat gebruikers niet het gevoel hebben dat ze lang moeten wachten op een reactie van de applicatie. Dit kan direct invloed hebben op hun tevredenheid en bereidheid om de applicatie te blijven gebruiken.

### Belang van Snelheid

Gebruikers hebben vaak impliciete verwachtingen als het gaat om de snelheid van een applicatie. Bijvoorbeeld, bij het inloggen of het opvragen van vluchtinformatie verwachten gebruikers dat dit vrijwel direct gebeurt. Als een applicatie hier niet aan voldoet, kan dit leiden tot frustratie en mogelijk verlies van gebruikers.

### Definitie van Snelheid

Om snelheid concreet te maken, kan het worden gedefinieerd in termen van:
- **Responstijd:** De tijd die de API nodig heeft om te reageren op een verzoek.
- **Verwerkingstijd:** De tijd die nodig is om een verzoek volledig te verwerken en een antwoord te geven.

### Specifieke Eisen

Bij Fontys Air kan snelheid worden gespecificeerd in meetbare termen om ervoor te zorgen dat de applicatie aan de verwachtingen voldoet:
- **Gemiddelde responstijd:** De API moet binnen 1vmilliseconden reageren op 95% van de verzoeken.
- **Piekbelasting:** Tijdens piekuren moet de responstijd onder 1,5 seconde blijven, zelfs bij een hoge belasting.

### Jmeter
Fontys Air werd getest met JMeter om te kijken of het voldoet aan de eisen van performance. Zoals je ziet, worden het inloggen, flight search en flight tracking getest. Het wordt ook getest dat je moet inloggen voordat je een flight search kan uitvoeren. Hieruit blijkt dat de API voldoet aan de eisen van gemiddelde responstijd en piekbelasting. Maar er was wel een probleem met de websockets waarbij 20% van de verzoeken faalden, en de reden hierachter is niet bekend.
![image](https://github.com/user-attachments/assets/d3f6a7f9-a3c8-434b-83f2-9c7dada793e8)

### Conlusie
Uit de tests blijkt dat Fontys Air grotendeels voldoet aan de gestelde eisen voor responstijd en piekbelasting, wat positief is voor de gebruikerservaring. Echter, het probleem met de websockets waarbij 20% van de verzoeken faalt, vereist nader onderzoek.

### Plan van Aanpak:

* Analyse van Websockets: Een gedetailleerde analyse uitvoeren om de oorzaak van de websocketproblemen te identificeren. Dit kan inhouden het loggen van foutmeldingen en het analyseren van netwerkverkeer.

* Optimalisatie: Op basis van de analyse resultaten verbeteringen implementeren om de betrouwbaarheid van de websockets te verhogen.

* Retesting: De verbeteringen opnieuw testen met JMeter om te bevestigen dat de problemen zijn opgelost en de prestaties consistent blijven.

* Monitoring: Een continue monitoring opzetten om toekomstige prestatieproblemen vroegtijdig te detecteren en aan te pakken.



## Veiligheid

Veiligheid is van essentieel belang voor de bescherming van zowel de applicatie als de gebruikers van Fontys Air. Dit betekent dat de applicatie beschermd moet zijn tegen een breed scala aan bedreigingen, van ongeautoriseerde toegang tot data tot kwetsbaarheden die misbruikt kunnen worden door kwaadwillende gebruikers. Het beschermen van gevoelige gebruikersinformatie, zoals persoonlijke gegevens en betalingsinformatie, is hierbij cruciaal.

### Eisen voor Veiligheid:
* Gegevensbescherming: Alle persoonlijke en betalingsgegevens moeten versleuteld worden opgeslagen en verzonden.
* Authenticatie: Gebruikers moeten veilig kunnen inloggen zonder dat hun gegevens blootgesteld worden aan risico’s.
* Bescherming tegen aanvallen: De applicatie moet bestand zijn tegen aanvallen zoals SQL-injecties en XSS.

### Inlogsysteem
Fontys Air gebruikt JSON Web Tokens (JWT) voor authenticatie. Dit systeem is eenvoudig te schalen en biedt stateless authenticatie, wat betekent dat er geen server-side sessies nodig zijn. JWT’s worden in een HTTP-only cookie opgeslagen om bescherming te bieden tegen XSS-aanvallen. Daarnaast worden refresh tokens gebruikt om de beveiliging verder te verbeteren.

#### Zwakke punten
Een nadeel van JWT’s is dat, bij diefstal, een aanvaller toegang heeft tot de applicatie totdat het token verloopt (meestal na 10 minuten). Ook blijft een JWT actief na uitloggen totdat het vervalt. Dit is echter acceptabel gezien de eisen van het systeem, aangezien de kans op misbruik beperkt is door de korte levensduur van de tokens en het gebruik van refresh tokens.

### Gegevensbescherming
Alle persoonsgegevens, inclusief gebruikersinformatie en betalingsgegevens, moeten veilig worden opgeslagen en verwerkt. Dit wordt bereikt door:

* Versleuteling: Het versleutelen van gegevens zowel tijdens verzending (via HTTPS) als in opslag, zodat ze niet in leesbare vorm toegankelijk zijn voor onbevoegden. Dit kan bijvoorbeeld worden bereikt door gebruik te maken van versleutelingstechnieken zoals AES-256.
* Veilige wachtwoorden: Wachtwoorden moeten worden gehasht met veilige hashingalgoritmen zoals bcrypt of Argon2, en nooit in platte tekst worden opgeslagen.
* Minimale opslag: Alleen de noodzakelijke gegevens moeten worden opgeslagen, en gevoelige informatie moet alleen worden opgeslagen zolang dat nodig is.

### Testen van Beveiliging: 
* Automatische Scanners: Gebruik tools zoals OWASP ZAP of Burp Suite om automatisch SQL-injecties op je applicatie te testen. Deze tools kunnen kwaadaardige payloads genereren en proberen SQL-injectie-aanvallen op verschillende endpoints uit te voeren.

* Manuele Testen: Handmatige testtechnieken kunnen ook helpen bij het opsporen van kwetsbaarheden. Dit kan bijvoorbeeld inhouden dat je probeert SQL-injectie-payloads in formulierinvoervelden of URL-parameters in te voeren

## Beschikbaarheid

Naast snelheid en veiligheid is beschikbaarheid een cruciale eis voor Fontys Air. De applicatie moet betrouwbaar zijn en minimale downtime hebben:

- **Uptime:** De applicatie moet een uptime van 99.9% hebben, met geplande onderhoudsperiodes buiten piekuren.

### Implementatie

- **Prestatietesten:** Regelmatige prestatietesten om de snelheid te waarborgen.
- **Monitoring:** Continue monitoring van de applicatie om de beschikbaarheid en prestaties in realtime te volgen.

# Conclusie

Niet-functionele requirements zoals snelheid, veiligheid, en beschikbaarheid spelen een cruciale rol in het succes van Fontys Air. Door deze eisen duidelijk te definiëren en regelmatig te evalueren, kan de applicatie een optimale gebruikerservaring bieden en aan de verwachtingen van alle stakeholders voldoen.
