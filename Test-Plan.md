Hier komen alle tests die geschreven zijn voor dit programma, met een korte technische uitleg over de methode die is gevolgd bij het maken van de tests.

# test omgeving 
Er zijn twee testomgevingen opgezet voor het testen van dit project. De eerste omgeving is geïntegreerd in de pijplijn. Meer informatie hierover is te vinden in het gedeelde releaseplan.

Voor de tweede testomgeving wordt het apparaat van de ontwikkelaar gebruikt om de testen uit te voeren, specifiek de end-to-end (E2E) testen. Deze testen vereisen de backend, frontend en database om volledig te kunnen functioneren.

Om het testen te vereenvoudigen, is er een script geschreven dat de Docker Compose-configuratie opstart, de database leegt en vult met de benodigde gegevens voor de E2E-testen.

# Unittest
Voor unittest hebben we de keuze gemaakt om geen unittests te schrijven voor dit programma, maar ervan uit te gaan dat deze al uitgevoerd hadden moeten worden. De reden hiervoor is dat er in het vorige semester al voldoende unittests zijn geschreven. Het is echter belangrijk dat we ervan uitgaan dat deze tests zijn uitgevoerd, omdat anders de tests die gebruikmaken van unittest niet meer geldig zouden zijn.

# integration tests
voor intergratie testen zijn er 3 testen geschreven zijn wel op twee verschillende manieren geschreven.

## methode 1 
De eerste methode houdt in dat we een controller aanroepen met meegegeven data en vervolgens controleren of het antwoord dat we terugkrijgen overeenkomt met de verwachtingen. Dit wordt beschouwd als een vorm van een "Oberintegratie"-test, wat ook wel een systeemtest wordt genoemd.

Deze methode is handig voor dit programma omdat de backend slechts uit twee lagen bestaat: de logic-laag en de repository-laag. Dit maakt het eenvoudiger om de werking van het systeem in zijn geheel te testen.

Een nadeel van deze testmethode is echter dat het bij complexere scenario's, zoals inloggen, minder nauwkeurig kan zijn in het identificeren van fouten. Bij een inlogproces worden bijvoorbeeld twee servicelagen en twee repositories gebruikt om een gebruiker in te loggen, een JWT-token te genereren en een refresh-token aan te maken. Als er iets misgaat, kan deze testmethode niet altijd precies aangeven waar het probleem ligt.

hier onder zie je alle onderdelen die getest worden bij "system test" van inloggen

![image](https://github.com/user-attachments/assets/f8b18bf3-c6c1-474b-b31f-2bdcc9293fa2)

## methode 2
Methode 2 richt zich op meer gedetailleerde tests, waarbij de communicatie tussen twee lagen wordt getest. Een voorbeeld hiervan is een test die controleert of de service-laag van de gebruiker correct samenwerkt met de JWT-service. Hierbij wordt nagegaan of de verwachte gegevens worden geretourneerd door de methode die in de JWT-service wordt aangeroepen.

Met deze methode is het mogelijk om fouten specifieker op te sporen. Dit type test wordt vaak gebruikt in situaties waarin twee verschillende teams afzonderlijke servicelagen ontwikkelen die met elkaar moeten samenwerken. Het helpt om zeker te stellen dat alles volgens verwachting functioneert.

Hieronder zie je alle onderdelen die worden getest bij een "standaard integratietest" van het inlogproces

![image](https://github.com/user-attachments/assets/25652ed6-323b-49d3-a641-094e68a59346)

# End-to-End test 
Over end-to-end (E2E) testen waren er verschillende meningen over hoe deze uitgevoerd moesten worden. In dit project is gekozen voor een aanpak waarbij zowel de eerste "end" als de tweede "end" het gebruikersscherm zijn. Hiermee wordt bedoeld dat alleen functionaliteiten worden getest die de gebruiker daadwerkelijk ziet en ervaart.

Bijvoorbeeld: wanneer een gebruiker zich registreert, controleer ik alleen of de gebruiker direct wordt ingelogd (zoals de applicatie zou moeten doen) en of de gegevens correct in de local storage worden opgeslagen. Ik controleer echter niet of de gebruiker daadwerkelijk in de database wordt aangemaakt, omdat dit het domein is van integratie- en unittests (zie hierboven voor meer informatie).

De andere optie, waarbij de eerste "end" het gebruikersscherm is en de tweede "end" de database, was minder logisch in dit project. Hiervoor zijn immers al andere tests ontwikkeld, en het doel van E2E-tests is juist om de gebruikerservaring te testen in plaats van technische details van de backend.

![image](https://github.com/user-attachments/assets/8443216c-a271-4b81-9bb0-dcd87b7d470d)




