# Design och utveckling
Här beskrivs kod och kodmoduler, förslag för ansvarsområden för utvecklare, utvecklingsramverk och organisation,
implementationstruktur och driftanvisningar för produkten. En mer noggrann beskrivning finns i ett Design-dokumentet, i en Utvecklingsplan och i ett Implementations- och driftdokument.
## Utveckling av kod
* Frontend utvecklas i HTML, CSS, JavaScript med ramverket...
* Databasen utvecklas i SQL...
* namngivning av variabler, konstanter, funktioner, enlig...
* filer och filnamn namnges enligt följande...
* test av kod och system enligt följande, [se Test]()
* commit och push varje dag (innan hemgång), merge till master på fredagar efter gemensamt beslut i projektgruppen
* utvecklingsordning av kod och "release" - plan.
### Ansvarsområden för utvecklare
Innan design av källkoden börjar så är det bra att fundera på hur ansvars- och arbetsfördelning mellan de olika utvecklarna kan se ut. Önskan är att ha separerade kod-moduler (liten koppling mellan moduler och hög inkapsling) som kan utvecklas och testas var för sig.

Förslag på ansvarsområden:

1. Frontend - själva webbsidan.
2. Queries, API - queries till databasen, hur ska vi koppla dem till vår hemsida.
3. Databasen, modellen - skapa alla tabeller och sånt.
