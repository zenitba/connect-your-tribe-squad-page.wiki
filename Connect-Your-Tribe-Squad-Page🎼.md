# Analyseren 🔎
**Opdracht📋**

**In deze opdracht is het de bedoeling om een squadpage te ontwerpen voor alle eerder gemaakte visitekaartjes van de hele tribe van FDND.**


Voor de analyseer fase begonnen wij om als squad onze telefoons samen te leggen en daarna te bekijken hoe wij de telefoons konden filteren, zo zijn we er achter gekomen dat er echt veel verschillende manieren zijn om telefoons te filteren/sorteren zoals: grootte, kleur, geheugen, merk, vorm etc.

Ook heb ik in de analyse fase onderzoek gedaan naar allemaal verschillende soorten squad pages om te kijken hoe ik het best een squad page zelf kan maken voor school. Na het te bekijken van een paar pagina's ben ik uitgekomen op Spotify. 
Ik bedacht het idee om members als artiesten te plaatsen inplaats van als studenten.

# Ontwerpen 🎨

# Bouwen 👩🏾‍💻
**Dit project is gemaakt met Node, Express, EJS.**

Wat is **Node**: Node.js is een software platform waarmee ontwikkelaars JavaScript kunnen gebruiken om applicaties te bouwen die op de computer kunnen draaien, net zoals in een webbrowser. Het biedt veel handige functies en is populair vanwege de snelle en efficiënte manier waarop het met data kan omgaan.
**Met behulp van Node heb ik de API van squads erin kunnen zetten**
```node
import express from "express";

const url = "https://whois.fdnd.nl/api/v1/squad/squat-c-2022";
const data = await fetch(url)
    .then((response) => response.json())
    .catch((error) => error);

console.log(data);
```

Wat is **Express**:Express is een framework voor Node.js waarmee ontwikkelaars gemakkelijk web-applicaties en API's kunnen bouwen. Het biedt veel handige tools en functies om het proces te versnellen en te vereenvoudigen, en kan worden aangepast aan de behoeften van elk project. Express is erg populair en wordt veel gebruikt in de ontwikkeling van webtoepassingen en server-side applicaties.
**Met Node en Express kon ik van de API de data halen van de andere squads.**



Wat is **EJS**: EJS is een sjabloontaal waarmee ontwikkelaars dynamische HTML-pagina's kunnen maken in Node.js-applicaties. Het wordt gebruikt om variabelen, conditionele logica en herbruikbare componenten in HTML-pagina's in te voegen, waardoor het bouwen van webpagina's eenvoudiger en efficiënter wordt

# Integreren 🖊️

# Testen 🧪

# Code Design review🗣️