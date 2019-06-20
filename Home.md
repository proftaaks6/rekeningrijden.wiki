### Portal:
[Overheids systeem](http://192.168.24.72)

[Rekeningrijder applicatie](http://192.168.24.71)

Let op: links werken alleen in combinatie met VPN van SecLab

### Ontwikkeling:
De applicatie is ontwikkelt in Java Enterprise Edition. Verder heeft elk teamlid gebruikt gemaakt van de IntelliJ Idea IDE. Het project bestaat uit meerdere subsystemen en om deze reden hebben we meerdere losse modules in het project gezet. Door middel van Maven kunnen we belangrijke code tussen modules delen. We draaien het project lokaal in Payara tijdens het ontwikkelen en we gebruiken Docker voor de uiteindelijke deployment van releases.
### Project management:
Als versiebeheer tool gebruiken we github. Hierin hebben wij een organisatie aangemaakt voor onze proftaak groep. Binnen deze organisatie staan al onze repositories die we gemaakt hebben tijdens de proftaak rekeningrijden. Elke repository bestaat uit een master, development en feature branch. Een feature branch wordt gemaakt voor elke feature die wordt geïmplementeerd. Als deze feature volledig werkend is kan de feature branch gepushed worden naar de development branch. De development branch is de branch die alleen werkende code bevat. Aan het eind van elke sprint wordt de development branch gemerged met de master branch. De master branch is de productie branch. De git repositories zijn via de volgende link te vinden: https://github.com/orgs/proftaaks6/dashboard

Voor de tests en code coverage gebruiken we SonarLint. Deze is te vinden met de volgende link: https://sonarcloud.io/dashboard?id=proftaaks6_rekeningrijden

Voor de planning van de sprints hebben we Trello gebruikt. Onze Trello pagina kan via deze link bezocht worden: 
### Functionaliteit:
Voor het testen van functionaliteiten hebben we een testplan gemaakt. Dit testplan is via de volgende link te zien: https://dev.azure.com/362519/Rekeningrijden/_testManagement?planId=6&suiteId=8&_a=tests
Het project draaien:

Het project draait op het moment op een server van de Fontys. Het is mogelijk om de code vanuit Docker te draaien wanneer je verbonden bent met de Seclab omgeving van de Fontys. Dit kan gedaan worden via Cisco Anyconnect. De docker images zijn via deze link te vinden: https://hub.docker.com/u/carlotheunissen. 
