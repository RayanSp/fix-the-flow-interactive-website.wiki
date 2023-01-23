# fix-the-flow-interactive-website 

## Analyseren 
Nadat wij de opdracht hadden gekregen om een intereactie te verwerken in onze website, ben ik naar de mogelijkheden gaan kijken. Als snel dacht ik dat de beste optie was, om de interactie te verwerken in de test die de gebruiker moet maken op de website. Daarna ben ik gaan ontwerpen. 

## Ontwerpen
Tijdens het ontwerpen had ik meerdere ideeën, ik wist nog niet precies wat voor interactie ik moest maken. Eerst dacht ik aan een pop-up, dat leek mij uiteindelijk niet zo mooi. Daarna dacht ik aan een page-slide. Na elke vraag moest er een nieuwe vraag in-sliden. Hiervan heb ik een wireflow gemaakt, zie; https://github.com/RayanSp/fix-the-flow-wireflow

Hier nog een wat kleiner en simpeler ontwerp van de interactie:

![Foto 23-01-2023 10 44 54](https://user-images.githubusercontent.com/112861069/214010100-3e8b09d0-0f39-46ee-85b1-5c75d45e436f.jpg)


## Bouwen
Toen met ik begonnen met bouwen, dit ging niet zo soepel. Eerst was moest ik de test maken, voor elke vraag gebruikte ik een DIV. Als je op de button 'volgende' drukte, moest er een nieuwe DIV tevoorschijn komen en de andere moest niet meer zichtbaar zijn. Op zich was hier genoeg over te vinden op het internet, maar het toepassen op mijn code was wat moeilijker. Uiteindelijk lukte het, nu de page-slide nog. 

Het maken van de page-slide was niet erg moeilijk, hiervoor gebruikte ik keyframes en aan animatie die een x aantal seconde duurt. In het begin had ik de animatie aan de verkeerde DIV gekoppeld, daardoor werkte hij niet. Uiteindelijk zag ik dit in en koppelde ik de animatie wel aan de juiste DIV. Hierna werkte mijn animatie. 

Verder heb ik nog 2 extra dingen gebouwd met javascript. Om te beginnen heb ik iets gebouwd, waar het antwoord word gebruikt in de volgende vraag. Zie foto's hieronder;

<img width="452" alt="Schermafbeelding 2023-01-23 om 11 14 47" src="https://user-images.githubusercontent.com/112861069/214014284-8d7daf1a-9b5b-4174-8a7c-70ea64e5c698.png">

<img width="466" alt="Schermafbeelding 2023-01-23 om 11 14 56" src="https://user-images.githubusercontent.com/112861069/214014300-c8ae1c79-1d95-42b5-bad7-cadb124dd1dc.png">

Het bouwen hiervan was nogal een uitdaging, ik heb hiervoor veel tijd gespendeerd op MDN om research te doen. Het werkte ook niet gelijk, ik heb veel geprobeerd en uiteindelijk is het gelukt. Hier de code:

<img width="596" alt="Schermafbeelding 2023-01-23 om 11 17 56" src="https://user-images.githubusercontent.com/112861069/214014854-cc2bd6fe-609e-4238-a612-694c819e9b26.png">

Het andere heb ik gebouwd na de ontvangen feedback van de opdrachtgevers, dat is hieronder te zien.

## Integreren
Vervolgens heb ik mijn website online gezet en een linkje geplaatst in deze repo. Daarnaast heb ik ook issues aangezet zodat ik op vrijdag feedback kon krijgen. 

Hieronder is de feedback te zien van de opdrachtgevers van vinimini. Ik ben bezig geweest met het verwerken van deze feedback. Ik heb eerst de confirmpage gemaakt, hier worden alle antwoorden getoond die zijn ingevuld bij de test. Verder ga ik nog 2 vragen weghalen bij het aanmaken van een account, maar dit is niet echt een uitdaging. 

![Foto 23-01-2023 10 42 56](https://user-images.githubusercontent.com/112861069/214009314-fa1e6b01-7ce9-4132-b4b7-6fa3fc8a8f5c.jpg)

Confirmpage:

<img width="444" alt="Schermafbeelding 2023-01-23 om 10 52 15" src="https://user-images.githubusercontent.com/112861069/214009843-6206aeeb-38a5-4dd5-8c89-e6d0e20e9e58.png">

Ik moet hem alleen nog een beetje stylen, maar het moeilijkste gedeelte met javascipt is al gelukt. 

Javascript:

<img width="941" alt="Schermafbeelding 2023-01-23 om 11 20 01" src="https://user-images.githubusercontent.com/112861069/214015238-674e80da-a269-44fe-804c-2e8e9212cf25.png">




## Testen
Om te kijken of alles goed ging heb ik de live-server extensie gebruikt in VSC. Na een aantal aanpassingen keek ik weer of alles klopte. 