Ik kijk terug op de meesterproef als een leerzame 5 weken. We hebben gewerkt voor een echte opdrachtgever (in ons geval 2 zelfs), hebben wekelijkse sprints gedaan met daarin code & design reviews en meetings met de opdrachtgever, en we hebben nieuwe technieken geleerd. Dit heeft geresulteerd in een mooi prototype waar de opdrachtgever ook echt iets aan heeft.

## Proces
De start van het project verliep iets wat moeizaam. De opdracht is nog niet helemaal duidelijk, je hebt nog geen ideeën en de API's lijken lastig. Echter was dit na de eerste meeting helemaal verholpen. In gesprek gaan met de opdrachtgever en je vragen kunnen stellen helpt een hoop. Hierna hebben we wekelijkse meeting gehad waarin we voortgang konden laten zien en feedback konden vragen. Ook waren ze bij de Voorhoede erg behulpzaam en meedenkend, wat dit project heeft ondersteund.

## Samenwerken
Onze (mijn groepje en ik) concepten leken de eerste 2 weken best veel op elkaar. Hierdoor hebben Zain en ik besloten samen te werken en 1 uitgebreid prototype te maken. Het samenwerken in code vind ik vaak nog wel lastig en onhandig werken. Dit project verliep dit eigenlijk juist heel goed. We hadden een GitHub projects aangemaakt voor onze to do's en voortgang (https://github.com/zainuwachtig/hoe-fossielvrij-is-deze-laadpaal/projects/1) en hebben samengewerkt in 1 repository & Figma bestand. Hierdoor verliep dit eigenlijk best soepel en hebben we elkaar kunnen versterken waar nodig.


# Kennis van de vakken
Tijdens deze meesterproef heb ik veel van de kennis uit voorgaande vakken gebruikt. Ook heb ik sommige dingen expres niet in ons prototype verwerkt. Ik zal per vak toelichten welke kennis ik erin heb verwerkt.

## Web App From Scratch
Web App From Scratch was ons eerste vak waar we leerde een single page web app te maken. Veel dingen die ik hier heb geleerd heb ik ook toegepast op de meesterproef. Denk aan het ontwerpen van een goede (en mooie) interface met de verschillende states, het werken met een API (in onze meesterproef hebben wij er 6(!) gebruikt) en het structureren van code in modules en in ons geval ook components. Dit vak is dus heel erg leerzaam geweest voor deze meesterproef.

## CSS to the Rescue
CSS to the Rescue heeft mij geholpen om CSS verder te ontdekken. In dit vak kwam ik erachter dat veel meer mogelijk is in alleen CSS dan ik dacht. Al deze dingen zijn mooi meegenomen op efficiëntere en betere CSS te schrijven, en dus ook voor deze meesterproef. Vooral bij onze CO2 visualisaties in ons meesterproef prototype kwam deze nieuw opgedane kennis goed van pas om zo animaties te kunnen maken.

## Progressive Web Apps
Bij Progressive Web Apps leerde we een server side rendered applicatie te maken met een Service Worker. Ook van dit vak heb ik veel dingen toegepast in onze meesterproef. Ons prototype is namelijk niet allen met Svelte, maar met SvelteKit gemaakt. Door middel van SvelteKit kun je een 
server side rendered applicatie maken ipv client side rendered wanneer je alleen Svelte gebruikt. Ook hebben we verschillende performance tips meegenomen vanuit dit vak, waardoor we in lighthouse 100% scoren (zelf op de ge-deployde versie). Een service worker hebben we er bewust niet in verwerkt. We maken immers een prototype en geen eindproduct. De voordelen wegen in dit geval dus niet op tegen de tijd die we kwijt zijn aan het implementeren van een service worker.

## Browser Technologies
Bij Browser Technologies leerde we over applicaties voor alle browsers te maken en gebruik te maken van progressive enhancement. Wij hebben in ons project hier rekening mee gehouden door bijvoorbeeld tijdens het compileren van de SCSS prefixes te laten toevoegen zoals je kunt zien hieronder:

````css
-webkit-transition: 1s;
transition: 1s;
````

Hierdoor wordt de css ook nog begrepen door oudere browsers. Verder is onze applicatie ook progressive enhanced, je kunt namelijk de applicatie nog prima gebruiker zonder JavaScript. Enkel de QR scanner doet het dan niet meer.

## Human Centered Design
Tijdens Human Centered Design hebben we veel geleerd over Accessibility, Design Principles & User Needs. Een aantal dingen hebben we hiervan meegenomen voor het prototype. We hebben rekening gehouden met de Design Principles en hebben na gedacht over wat onze gebruikers nou precies willen. Accessibility hebben we minder op gefocust in onze applicatie. Dit komt omdat het een prototype is en we het voor de demonstratie niet waard vonden om de tijd die we hebben te focussen op het meer accessible maken.

## Real-Time Web
Als laatste hebben we het vak Real-Time Web. Bij Real-Time Web leerde we over sockets en het real-time maken van dat in je applicatie. In onze applicatie hebben we geen sockets toegepast. De data die we via de API's ophalen veranderd niet om de seconde of minuut, dus het was voor ons de keuze om deze data niet real-time te maken met sockets, maar hem alleen op te halen wanneer de gebruik hier om vraagt.

# Blije klant
Als laatste was het belangrijk om te zorgen voor een blije klant, in ons geval de opdrachtgevers GreenCaravan en de Voorhoede. Wij hebben dinsdag de eindpresentatie bij hun gegeven, waarna wij veel positieve feedback hebben ontvangen. Ze gaven aan weer nieuwe inzichten gekregen te hebben en zullen verder gaan aan de ontwikkeling van hun producten. Missie geslaagd dus.
