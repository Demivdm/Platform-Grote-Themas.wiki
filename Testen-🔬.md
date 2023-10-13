# Testfase

## Feedback opdrachtgever

### Meeting Irene 12 oktober 2023

Je moet op meerdere categorieën kunnen filteren(misschien visueel aangeven dmv checkbox). Tags  misschien onder video ipv onderaan, dit kunnen we laten testen door collega's van Irene.  formulier mag meer bovenaan de pagina. (tekstuele tips) Upload formulier veranderen upload werkvorm . "Naam van de video" ipv "beschrijving van de video". Optie om pdf bestanden toe te voegen verduidelijken. max drie extra bestanden laten toevoegen. Video moet verplicht worden (dit aangeven met een sterretje of op een andere manier), de bestanden toevoegen is optioneel. Het ziet er goed uit qua design, het is een meer gebruikersvriendelijk design. Voorbeeld foto vak toevoegen aan formulier.

## Feedback van joost
Api id allemaal engels en het cms gedeelte kan de werkvormen gewoon nederlands. Probeer de code allemaal engels te houden.

## Login
Tristan heeft op een aantal punten de login page getest:
* **Performance** - Hoe snel is de page?
* **Accessibility** - Is de page toegankelijk?
* **HTML Validator** - Is de HTML semantisch?

### Performance
De performance is getest met behulp van Lighthouse

<img src="https://github.com/Demivdm/Platform-Grote-Themas/assets/43402897/aac7ef63-8d15-4d39-af67-50e55710cb64" width="500">

Met een score van 94/100 is de performance al vrij goed. Het verbeteren van de FCP en LCP score is lastig aangezien er gebruik wordt gemaakt van benodigde dependencies waar wij geen invloed op hebben. 

### Accessibility
De accessibility is ook getest met behulp van Lighthouse

<img src="https://github.com/Demivdm/Platform-Grote-Themas/assets/43402897/e82c19d0-3326-4067-92a6-9179c68204b9" width="500">

Met een score van 100/100 is de accessibilty goed volgens Lighthouse. Echter kunnen wij nog een aantal handmatige tests doen om te checken of alles echt accessible is.

* Tab volgorde & focus

  * De tab volgorde is correct, maar er missen nog outlines voor waar de gebruiker zich op dat moment bevindt. Dit kan opgelost worden door een outline toe te voegen aan alle, of de specifieke, elementen.
  <br>

  ```css
  *:focus{
    outline: 1px solid pink;
  }
  ```

* Screen reader
  * Het is belangrijk dat gebruikers met een screen reader de juiste informatie horen. Om dit te testen maak ik gebruik van de ingebouwde verteller van Windows. Hier krijg ik onder andere te horen dat ik mijn email moet invullen en krijg ik te horen dat het om een log in button gaat. Bij deze is de test dus geslaagd.

