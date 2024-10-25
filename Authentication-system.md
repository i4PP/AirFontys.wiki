# Introductie

Voor deze applicatie is een **betrouwbaar en veilig inlogsysteem** noodzakelijk, zodat gebruikers veilig kunnen inloggen om tickets te bestellen. Aangezien er gevoelige gegevens, zoals betalingsinformatie, betrokken zijn, moet het systeem goed beveiligd zijn. Voor dit project is gekozen om **JSON Web Tokens (JWT)** te gebruiken voor authenticatie en autorisatie. Hieronder wordt uitgelegd waarom deze keuze is gemaakt en hoe het inlogsysteem werkt.

## JSON Web Tokens (JWT)

Een **JSON Web Token (JWT)** is een compact en URL-veilig token dat gebruikt wordt om informatie tussen partijen veilig over te dragen in de vorm van een JSON-object. JWT's worden veel gebruikt voor authenticatie en autorisatie in webapplicaties vanwege hun schaalbaarheid en veiligheid, vooral in omgevingen die geen server-side sessiebeheer vereisen.

JWT's bestaan uit drie delen:

1. **Header**: Bevat het type token (bijvoorbeeld JWT) en het encryptie-algoritme dat wordt gebruikt (zoals HMAC of RSA).
2. **Payload**: Bevat claims, oftewel gegevens zoals gebruikers-ID's of rollen. Aangezien deze claims zichtbaar zijn, worden gevoelige gegevens vaak vermeden.
3. **Signature**: Bevestigt de integriteit van het token door een combinatie van de header, payload en een geheime sleutel te versleutelen, zodat het token niet kan worden aangepast.

JWT's worden vaak meegestuurd in de header van een HTTP-verzoek, waardoor ze een stateloos authenticatiesysteem ondersteunen. De veiligheid van JWT's is afhankelijk van de geheime sleutel en het encryptie-algoritme, wat essentieel is bij het verwerken van gevoelige gegevens zoals betaal- en gebruikersinformatie.

### Voordelen van JWT

De belangrijkste voordelen van JWT's voor dit project zijn:

- **Stateless authenticatie**: JWT’s bevatten alle informatie die nodig is voor authenticatie binnen het token zelf. Er is geen server-side opslag nodig, wat de schaalbaarheid verhoogt en de belasting van de server verlaagt.
- **Schaalbaarheid**: JWT’s werken goed in omgevingen met meerdere servers (bijvoorbeeld microservices). Omdat het token alle nodige informatie bevat, hoeven servers geen sessiestatus te delen.

### Nadelen van JWT

- **Uitloggen**: Bij het uitloggen blijft de JWT geldig tot de vervaldatum, waardoor een gebruiker technisch gezien nog toegang heeft totdat het token verloopt.
- **Risico bij diefstal**: Als een JWT wordt gestolen, heeft een aanvaller volledige toegang zolang het token geldig is.

## Implementatie van het inlogsysteem

In het onderstaande sequentiediagram wordt het inlogproces weergegeven:

1. **Inloggen**: De gebruiker stuurt inloggegevens naar de auth-API.
2. **Validatie**: De auth-API controleert de inloggegevens. Als deze correct zijn, wordt een JWT aangemaakt met informatie over de gebruiker.
3. **Beveiliging**: De JWT wordt opgeslagen in een HTTP-only cookie, wat voorkomt dat JavaScript toegang heeft tot het token. Dit beschermt tegen cross-site scripting (XSS)-aanvallen.
4. **Refresh Tokens**: Om een extra beveiligingslaag toe te voegen, worden ook **refresh tokens (RT's)** gebruikt. Dit zorgt ervoor dat, zelfs als een JWT wordt gestolen, een aanvaller slechts beperkte toegang heeft. Een refresh token wordt opgeslagen in een database en slechts de auth-API houdt bij welke RT's geldig zijn.

![image](https://github.com/user-attachments/assets/89c9dc8c-7434-431f-8e9b-aa4e32ece3e8)

## Refresh Tokens

### Wat is een Refresh Token?

Een **refresh token (RT)** verlengt de gebruikstijd van een JWT zonder dat de gebruiker opnieuw hoeft in te loggen. In dit project is een JWT slechts 10 minuten geldig. Zodra het token verloopt, wordt een verzoek naar de auth-API gestuurd om een nieuwe JWT aan te maken. Tegelijkertijd wordt ook een nieuwe RT aangemaakt, en de oude RT wordt inactief gemaakt in de database. Hoewel dit de stateless aard van JWT’s iets verandert, is het voordeel dat alleen de auth-API de status van RT’s hoeft bij te houden.

### Wat als een Refresh Token wordt gestolen?

Als een refresh token wordt gestolen, kan de aanvaller proberen een nieuwe JWT aan te vragen. Aangezien de gebruiker echter nog actief is, zal hij ook een verzoek met het oorspronkelijke RT indienen. De auth-API detecteert dan dat het RT al is gebruikt, waardoor duidelijk wordt dat het RT mogelijk is gestolen. In dat geval worden alle actieve RT's voor deze gebruiker inactief verklaard en wordt de gebruiker gevraagd opnieuw in te loggen.

## Zwakke punten en oplossingen

Bij diefstal van een JWT of RT heeft een aanvaller nog steeds beperkte toegang. Als een JWT wordt gestolen, heeft de aanvaller nog 10 minuten toegang, aangezien het token pas bij de volgende vernieuwing vervalt. Hetzelfde geldt voor de situatie na uitloggen: als de server net een nieuwe JWT heeft aangemaakt voordat de gebruiker uitlogt, blijft deze JWT nog geldig gedurende de rest van zijn looptijd.

Een mogelijke oplossing is om een **blacklist** te gebruiken voor ongeldig verklaarde tokens, zodat een JWT direct ongeldig wordt na uitloggen of diefstal. Dit zou echter de stateless voordelen van JWT’s verminderen, aangezien sessie-informatie opgeslagen moet worden. In dit project wordt deze oplossing niet toegepast om de efficiëntie en schaalbaarheid van JWT's te behouden.

## Conclusie

Het gekozen systeem met JWT's en refresh tokens biedt een goede balans tussen **veiligheid** en **schaalbaarheid**. Door JWT’s stateless te houden, kunnen we de applicatie eenvoudig opschalen, terwijl refresh tokens een extra beveiligingslaag bieden tegen diefstal. Toch blijven er beperkingen, zoals het feit dat een JWT enkele minuten toegang biedt bij diefstal of uitloggen. Voor situaties waarin verhoogde beveiliging vereist is, zou een blacklistsysteem kunnen worden overwogen, hoewel dit afbreuk doet aan de stateless voordelen van JWT's.
