# Bouwen

## Setup
We zijn dit project begonnen met de setup van een SvelteKit project. Dit hebben wij gedaan met behulp van de volgende commands:
```
npm create svelte@latest
npm install
```

## Globals
Vervolgens zijn we aan de slag gegaan met de global css file. Hier definiëren wij root variabelen, reset classes, font imports en general css.

```css
// Root variables
:root{
    --color-hva-blue: #351EB6;
    --color-hva-navy: #1E1649;
    --color-hva-pink: #F25379;
    --color-hva-green: #02857D;
    --color-white: #FFFFFF;
}
```

```css
// Reset classes
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

ul{
    list-style-type: none;
}

a{
    text-decoration: none;
}

a:focus-visible, button:focus-visible, input:focus-visible, textarea:focus-visible {
    outline: none;
}
```

```css
// Font imports
@font-face {
    font-family: 'Open Sans';
    src: url('../fonts/OpenSans-VariableFont_wdth\,wght.ttf');
}
```

## Demi's bouw proces

Eerst moest ik erachter komen hoe Hygraph werkt. Na wat stoeien met het programma kwam ik erachter dat je eerst een model moet maken. In dit model kan je dan vervolgens de gemaakte componenten toevoegen. Daarna kan je de content invullen bij "content" dan krijg je het aangemaakte model te zien. Vervolgens kan je publishen, dan krijg je de pagina ook bij assets te zien. Uit de api playground kreeg ik de queries. Maar vanaf dat punt wist ik niet meer hoe ik verder moest. Ik heb nog een aantal dingen uitgeprobeerd maar niks leek echt te werken. Uiteindelijk heb ik Tristan gevraagd of hij wilde uitleggen hoe je data op kunt halen. Op 11 oktober zijn Tristan, Amir en ik bij een groot scherm gaan zitten zodat Tristan kon uitleggen hoe de data opgehaald moest worden. Onder "Data ophalen met graphql" heb ik mijn aantekeningen gemaakt van wat Tristan heeft laten zien. Verder heb ik vragen gesteld en de antwoorden hierop bij het volgende kopje gedocumenteerd.

### Data ophalen met graphql

.env bestand staan alle linkjes naar hygraph zelf. Je maakt in het .env bestand een variabel aan met de linkjes naar de cms. de hygraph link komt uit project settings bij de api content. De link is een endpoint. verschil tussen high performance en normale hygraph. latency is vertraging, de high performance is sneller. 

je importeert eerst de graphql package.  In een js bestand wordt de link geexporteerd. Er zitten standaard dingen in de package die je aan kunt roepen (zoals gql). Daarna importeer je in een +page.server bestand gql (dit is standaard vanuit de package). Vervolgens importeer je ook weer de hygraph linkjes die je eerder in een variabel hebt gezet. 

De queries haal je uit de api playground. Je moet alleen nog wel de query in een variabel zetten. 
load() zit in sveltekit zelf. het is een functie om de data pas te gaan laden wanneer de pagina is geladen. Er moet om de query nog wel een variabel gezet worden. 

met return data wordt alle data die daarboven in een query is gedefinieerd gestuurd naar welke pagina je wilt. 

Daarna roep je in een .svelte bestand de data aan door te beginnen met "data" en vervolgens . met wat je daarachter wilt ophalen. Dus in dit geval bijvoorbeeld werkvormen. 

Om data op te halen moet de de js binnen {} staan. Verder moet je # aan het begin zetten voordat je js in svelte kunt gebruiken. Wanneer je iets sluit kun je {/if of else of wat je hebt geopend} gebruiken om te sluiten. 

Switch statement is een soort geupgrade versie van eeen if statement. Zodat je niet de hele tijd if else hoeft te gebruiken. Wanneer er meer dan twee opties zijn gebruik je een switch statement.

Je gebruikt backticks om de query heen om de data op te halen. De query is een string waardoor het tussen backticks moet. Door backticks te gebruiken kan je ook nog variabele toevoegen en deze in de svelte pagina binnen backticks aanroepen. 

### Tips voor Demi

 Sveltekit extensie kan handig zijn. Github copilot is ook handig om te gebruiken, 

### Bronnen

https://hygraph.com/docs/guides/schema/components

## Tristan's bouw proces

Ik ben aan de slag gegaan met het maken van de login voor de website. Ik heb hierbij gekeken naar de mogelijkheden en heb gekozen tussen twee opties. 

Een van deze opties is het gebruiken van een email/password combo. Deze lijst komt dan in Hygraph te staan en bij elke inlogpoging vergelijk ik dan de ingevulde waardes met de waardes uit Hygraph. Deze manier brengt risico met zich mee, omdat mogelijke database leaks toegang kunnen geven tot alle accounts. Dit is de reden dat ik heb gekozen voor de tweede optie voor inloggen.

### Supabase - Magic links
De tweede optie voor het inloggen is het gebruiken van magic links. Bij magic links wordt er geen gebruik gemaakt van een email/password combinatie, maar wordt er enkel gebruik gemaakt van een email om in te loggen. Er wordt tijdens het inloggen een code aangemaakt waar de user mee kan worden geverifieerd. Zodra de gebruiker op de link in de email klikt, wordt de gebruiker doorverwezen naar de website waar ze nu ingelogd zijn. Deze manier zorgt ervoor dat er minder gevolgen zitten op het lekken van de database, omdat deze enkel uit emailadressen bestaat. Ook maakt deze manier het makkelijker voor gebruikers om in te loggen, omdat ze geen wachtwoord hoeven te onthouden.

<img width="836" alt="image" src="https://github.com/Demivdm/Platform-Grote-Themas/assets/43402897/65c1d2fb-67a7-41fd-b373-cf01f4632930">

## Amir's bouw proces

Ik ben begonnen met het opzetten van de code omgeving, maar omdat we een merge conflict hebben gehad, moesten we weer vanaf het begin beginnen, dus heeft tristan weer een code omgeving opgezet.

Ik heb nu op basis van deze bron een formulier in svelte gebouwd
https://www.youtube.com/watch?v=5bpYWxq7seo&t=83s