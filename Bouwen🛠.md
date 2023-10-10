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

Eerst moest ik erachter komen hoe Hygraph werkt. Na wat stoeien met het programma kwam ik erachter dat je eerst een model moet maken. In dit model kan je dan vervolgens de gemaakte componenten toevoegen. Daarna kan je de content invullen bij "content" dan krijg je het aangemaakte model te zien. Vervolgens kan je publishen, dan krijg je de pagina ook bij assets te zien. En dan moet je het nog via assets publishen? Dat is niet helemaal het geval volgens mij is assets alleen voor de afbeeldingen?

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