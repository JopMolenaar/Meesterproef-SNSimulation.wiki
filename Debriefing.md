# Debrief: Ontwikkeling van een Front-End voor een Interactieve Social Media Simulator

## 🤔 Beschrijving van het Project 

Dit project gaat over de ontwikkeling van een nieuwe front-end voor een interactieve social network simulator. Deze simulator stelt gebruikers in staat om verschillende parameters van een sociaal netwerk en nieuwsberichten in te stellen. Gebruikers kunnen kenmerken van gebruikers, vrienden, het aantal gebruikers en sociale netwerkinstellingen configureren. De simulator visualiseert hoe de specifieke inhoud van nieuwsberichten, likes en shares de verspreiding van nepnieuws beïnvloedt.

### 🎯 Het doel

Het doel van de simulator is om aan te tonen hoe een sociaal netwerk in elkaar zit, hoe het algoritme ervoor zorgt dat je niet alle kanten van een onderwerp ziet en hoe je uit zo'n bubbel kan komen. 

### ⚙️ Hoe werkt het 

De gebruiker moet het netwerk kunnen opzetten door mensen aan te kunnen maken en karakter eigenschappen te kunenn geven zoals [introvert, extravert, goedgelovig, sociaal, asociaal.] Daarna zou de gebruiker via onze gebouwde interface het netwerk kunnen beinvloeden, en delen daarvan kunnen simuleren door op een knop "step" te drukken. Door later weer eigenschappen te kunne veranderen nadat de bubbels zijn ontstaan, zou je kunnen demonstreren hoe je uit zo'n bubbel zou kunnen komen.

De gebruiker zou zoveel mogelijk mensen kunnen toevoegen als die zelf wilt (als zijn browser en hardware dit aankan). Als dit onoverzichtelijk wordt, zou hier een oplossing voor moeten komen om het op een andere manier weer te geven zodat het overzichtelijk blijft. 

Nodes worden vanzelf influencer als ze een bepaalde grote en hoeveelheid infolinks hebben. Als dit gebeurt zou de influencer elke step content sturen naar zijn/haar vrienden. 

Hoe meer content een persoon krijgt van iemand en die content leuk vind, hoe sneller die persoon naar die andere persoon toe gaat. Als die persoon de content niet leuk vind beweegt hij er van af. 

Er bestaat een kans dat iemand een post ziet en vrienden maakt door een kans berekening die gebaseerd is op zijn of haar gedrags kenmerken.

### 📖 User stories

De opdracht bestaat uit drie user stories. Dit zijn:

1. Als gebruiker wil ik een sociaal netwerk kunnen configureren door het aantal gebruikers, gebruikerskenmerken en -rollen (bijvoorbeeld "influencers") en de relaties tussen gebruikers ("vrienden") in een netwerkgrafiek te tonen, zodat ik begrijp hoe een sociaal netwerk is gestructureerd.
Hoe verspreidt informatie zich door een sociaal netwerk?

2. Als gebruiker wil ik de eigenschappen van een nieuwsbericht en de interacties (likes, shares, comments) kunnen configureren en in een netwerkgrafiek tonen, zodat ik begrijp hoe informatie zich verspreidt door een sociaal netwerk.
Hoe werkt een aanbevelingssysteem?

3. Als gebruiker wil ik de eigenschappen van het aanbevelingssysteem kunnen configureren en in een netwerkgrafiek tonen, zodat ik begrijp hoe algoritmes de verspreiding van verschillende soorten nieuws door een sociaal netwerk versterken, wat kan leiden tot polarisatie (filterbubbels).
Planning

User story 1 heeft hierin de hoogste prioriteit en daarna kunnen we door naar US 2 en 3. Het belangrijkste is dat we iets maken waar Responsible IT later verder op kan werken. 

### 👤 De opdrachtgever

Het lectoraat Responsible IT van de Hogeschool van Amsterdam is de opdrachtgever voor dit project. Responsible IT richt zich op het onderzoeken van digitale technologieën die bijdragen aan het welzijn van mens, maatschappij en planeet. Dit doen ze door middel van praktijkgericht onderzoek en het ontwikkelen en testen van experimentele software tools en prototypes.

De product owner is Yuri Westplat. Rick van kersbergen en Tabish Nanhekhan werken als programmeurs aan dit project.

### 👥 De doelgroep

De doelgroep zijn in eerste instantie studenten van de Minor desinformatie en misinformatie. Daarna zou het ook gebruikt kunnen worden voor andere studenten en kinderen. 

## 🧩 Wat is er al

Responsible IT heeft al meerdere versies van deze social network simulator gemaakt. Een daarvan die best goed werkt is in python gemaakt en ziet er zo uit.

![python versie](./images/pythonversie.png)

Er zijn echter wel veel problemen met deze website. Het kost namelijk veel server resources, als je settings aanpast, past dat aan voor iedereen. Het is zo druk dat je bijna niet ziet wat er gebeurt. Het ies niet echt interactief en niet duidelijk hoe je het netwerk kan beinvloeden. En het belangrijkste is dat als je iets te ver in de simulatie komt, de server of je laptop crashed. 

Tabish en Rick hebben deze python versie nagebouwd in javascript en dit zag er zo uit.

![eerste javascript versie](./images/eersteJavascriptVersie.png)

Dit was helemaal interactief, echter was hier het grootste probleem dat er geen styling op zat. De user experience bleek extreem slecht en daardoor eigenlijk niet bruikbaar.

Je kan in deze versie 
- Mensen toevoegen (single click of random 10)
- Posts toevoegen (single click of random 10)
- mensen linken en unlinken
- posts liken en niet meer liken
- posts doorsturen naar vrienden 
- De belangrijkste persoon in het netwerk berekenen. 