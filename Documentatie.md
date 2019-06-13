# Infrastructuur
Hier een simpel overzicht van onze infrastructuur: https://i.imgur.com/vMDDNfq.png. Later in de documentatie worden de systemen nog wat uitgebreider uitgelegd. De range van de ipadressen loopt van 192.168.24.70 tot 192.168.24.78. De adressen worden dynamisch toegewezen aan de systemen.

# Functionaliteit
In dit hoofdstuk worden de functionaliteiten voor onze applicaties besproken. Beide applicaties hebben de functionaliteit voor een gebruiker om in te loggen. 

## Governmentsystem
* Tracker invoeren: Een werknemer kan een nieuwe tracker toevoegen. Op deze pagina staat alleen een knop met nieuwe tracker toevoegen. Als hierop gedrukt wordt wordt er een nieuw unieke tracker aangemaakt.
* Gebruikersgegevens wijzigen: Op de pagina zijn de huidige gegevens van een gebruiker te zien. Deze gegevens kunnen worden aangepast en worden opgeslagen. https://imgur.com/inSz9YD
* Gebruikersstatistieken weergeven: Op deze pagina zijn de gebruikersstatistieken te zien van een gebruiker.
* Gebruikers ophalen: Op deze pagina worden alle gebruikers weergegeven. Vanuit hier kun je ook de gebruikersstatistieken zien en een gebruiker aanpassen. https://imgur.com/0XHhwyg
* Voertuig linken aan een gebruiker: Op deze pagina kan een voertuig worden verbonden aan een gebruiker. https://imgur.com/IkALjlp
* Voertuig opslaan: Op deze pagina kan een nieuwe voertuig worden toegevoegd. https://imgur.com/rK95Do4
* Verplaatsingsdata weergeven: Op deze pagina wordt een kaart weergegeven met alle punten waar het voertuig is geweest.
* Voertuigen weergeven: Op de pagina worden alle voertuigen weergegeven. Vanuit hier kunnen ook voertuigen en hun verplaatsingsdata los worden bekeken.
* Nieuwe gebruiker toevoegen: Op deze pagina kunnen nieuwe gebruikers worden toegevoegd. https://imgur.com/ttH19Si

## Driversystem
* Facturen ophalen: Op deze pagina worden alle facturen van een gebruiker weergegeven. https://imgur.com/B7wgaSS
* Facturen bekijken en betalen: Op deze pagina kunnen gebruikers op een knop drukken om een factuur te betalen (als deze nog niet betaald is). Verder kunnen ze hier hun factuur herberekenen.


# Ontwerp

In dit hoofdstuk worden onze diagrammen besproken die we gemaakt hebben aan het begin van de proftaak. 

## Systeemdiagram

Via de volgende link kunt u ons systeemdiagram bekijken: https://imgur.com/TIhuLqa
Onze backend bestaat uit verschillende systemen: Movementsystem (paars), Invoicessystem (geel), Governmentsystem (groen), Usersystem (rood), Driversystem (wit) en Policesystem (roze). Achter de de systemen staan tussen haakjes welke kleur ze hebben in de afbeelding.

* Movementsystem: Het movementsystem bestaat uit MovementRegistrationService en MovementProxy. Het MovementRegistrationService slaat alle gegevens op die binnenkomen via het simulatiesysteem. Verder worden hier nieuwe trackers en nieuwe voertuigen toegevoegd. Het MovementProxysysteem vangt invalid data op en handelt dit af. Klassendiagram: https://imgur.com/cZCRR9R
* Invoicesystem: In het InvoiceSystem worden facturen gegenereerd voor de gebruiker. De gebruiker kan deze factuur inzien, regenereren en betalen. Verder kunnen er verschillende regio's worden opgeslagen met de prijs per regio. Klassendiagram: https://imgur.com/765r1ud
* Governmentsystem: In het Governmentsystem kunnen gebruikers worden toegevoegd, verwijderd en aangepast. Klassendiagram: https://imgur.com/2uaprba
* Usersystem: Hier worden gegevens van een gebruiker opgeslagen en de voertuigen die bij een gebruiker horen. https://imgur.com/omfA9KH
* Driversystem: Dit is het systeem waar de gebruiker inlogt en zijn facturen kan bekijken.
Policesystem: In het policesystem wordt bijgehouden waar welk voertuig rijdt en of deze gestolen is. https://imgur.com/E2H7XjG

# Links
Hieronder de links die van toepassing zijn voor onze proftaak:

## Planning
https://trello.com/b/7tPAdAr2/sprintplanning
## Notulen
https://drive.google.com/drive/folders/1b7fcnaGoPiLx96LsP4pKJBMvc03r4K37 
## Opleveringen
https://drive.google.com/open?id=1aA1B5UDrw9MQnl939VJxvQRqRLdT-TF6
## Broncode
https://github.com/proftaaks6/rekeningrijden.git
