# Design Principles

## Full Stack Applicatie
Een full stack applicatie omvat zowel de frontend (client-side) als de backend (server-side) componenten. Dit betekent dat de applicatie zowel de gebruikersinterface bevat waarmee gebruikers interacteren als de serverlogica en dataverwerking op de achtergrond. Een full stack ontwikkelaar werkt dus met zowel de technologieën voor de presentatie aan de voorkant als met de systemen en databases aan de achterkant.

## Frontend

### Vue.js
Voor de frontend van mijn project maak ik gebruik van **Vue.js** in combinatie met **TypeScript**, samen met andere pakketten zoals **Vue Router** en **Tailwind CSS** voor het ontwerp.

De reden dat ik voor Vue.js heb gekozen, is omdat ik nog nooit eerder met een JavaScript-framework heb gewerkt. Bij mijn onderzoek naar populaire frameworks stuitte ik op Vue.js, React en Angular. De meeste bronnen suggereren dat Vue.js eenvoudiger is om te leren dan React en Angular, dus heb ik daarvoor gekozen.

Met Vue.js kan ik alles realiseren wat nodig is voor mijn project. Voor de styling heb ik gekozen voor **Tailwind CSS**, omdat dit mij helpt om snel en efficiënt mooie, originele ontwerpen te maken. In tegenstelling tot **Bootstrap**, dat vaak gebruikmaakt van vooraf gemaakte ontwerpen, biedt Tailwind meer flexibiliteit terwijl het mijn workflow versnelt.

Voor het routeren binnen de website maak ik gebruik van **Vue Router**, omdat dit specifiek wordt aanbevolen voor Vue.js en goed wordt gedocumenteerd op de officiële website.

### TypeScript
Daarnaast heb ik **TypeScript** gekozen, omdat ik er in een eerder semester al kort mee had gewerkt. Dit project biedt de perfecte gelegenheid om mijn kennis ervan verder uit te breiden.

## Backend

### Java Spring Boot
Voor de backend maak ik gebruik van **Java Spring Boot**. Ik heb hiervoor gekozen omdat ik vorig jaar voornamelijk met C# heb gewerkt en nu mijn portfolio wil uitbreiden door nieuwe technologieën te verkennen. **Java** is een van de meest gebruikte programmeertalen, wat het een logische volgende stap maakt.

Mijn backend bestaat uit verschillende **API's**, die elk in aparte projecten zijn ondergebracht. Hierdoor kunnen ze onafhankelijk van elkaar draaien, zonder onderlinge afhankelijkheden of problemen. Voor meer details over de architectuur gebruik ik het **C4-model**, dat een grafische uitleg biedt over hoe de architectuur is opgebouwd.

### N-Layer Architectuur
Mijn backend volgt een **3-lagen architectuur**, waarbij de applicatielogica is verdeeld over verschillende specifieke lagen:

1. **Presentation Layer**
   - De presentation layer verwijst naar de frontend van mijn applicatie. Hier vinden alle interacties met de gebruiker plaats en wordt data weergegeven. Dit is het deel van de applicatie dat de gebruiker ziet en waarmee hij werkt.

2. **Controller**
   - De controller fungeert als schakel tussen de presentation layer en de service laag. Het ontvangt verzoeken van de frontend en stuurt deze door naar de service laag voor verdere verwerking.

3. **Service**
   - In de service-laag bevindt zich de logica die nodig is voor de verwerking van data. Deze laag handelt bijvoorbeeld complexe berekeningen of businesslogica af. In mijn website wordt bijvoorbeeld de afstand tussen twee luchthavens berekend op basis van hun coördinaten.

4. **Repository**
   - De repository-laag is verantwoordelijk voor het ophalen en opslaan van data. Hier worden de verbindingen met de database beheerd en worden de gegevens opgeslagen of opgehaald om door de service laag verwerkt te worden.

