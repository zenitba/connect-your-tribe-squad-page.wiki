# Analyseren 🔎
**Opdracht📋**

**In deze opdracht is het de bedoeling om een squadpage te ontwerpen voor alle eerder gemaakte visitekaartjes van de hele tribe van FDND.**


Voor de analyseer fase begonnen wij om als squad onze telefoons samen te leggen en daarna te bekijken hoe wij de telefoons konden filteren, zo zijn we er achter gekomen dat er echt veel verschillende manieren zijn om telefoons te filteren/sorteren zoals: grootte, kleur, geheugen, merk, vorm etc.
In deze fase hebben we een nieuwe team gevormd en hebben we besproken dat we vooral zelfstandig ter werk gaan in deze fase en tijdens de code-review elkaar feedback geven en helpen waar nodig.

Ook heb ik in de analyse fase onderzoek gedaan naar allemaal verschillende soorten squad pages om te kijken hoe ik het best een squad page zelf kan maken voor school. Na het te bekijken van een paar pagina's ben ik uitgekomen op Spotify. 
Ik bedacht het idee om members als artiesten te plaatsen inplaats van als studenten.

# Ontwerpen📝

In de ontwerpfase zijn we met onze team verschillende ideeën voor een squadpage gaan bedenken en schetsen. Aan de hand van de aangeboden principes die we hadden gekregen, zijn we als team gaan divergeren en convergeren van ideeën.

**Ideegeneratie**

Hierbij maakte we gebruik van een nieuwe techniek van verdeling van informatie. Dit hebben we gedaan doormiddel van wat hoort bij "Exacte" (Alfabetisch/Chronologisch ) en wat hoort bij "Abigue"(Doelgroep/Onderwerp). Zo konden we bepalen welk informatie we konden sorteren die we uit de WHOIS API wilden halen.

<img width="299" alt="Schermafbeelding 2023-04-03 om 12 18 49" src="https://user-images.githubusercontent.com/112856019/229482011-22f5e2a6-024d-4b69-ab20-fb8162ea77eb.png">

**Filter kiezen**

Je moest 10 verschillende schetsen maken met een filtersysteem van abigue of exacte.
Ik heb alleen in die 10 minuten 4 schetsen kunnen maken.

**schets 1**

<img width="338" alt="Schermafbeelding 2023-04-03 om 12 12 28" src="https://user-images.githubusercontent.com/112856019/229480581-5a113fb4-5321-4f58-9356-349f4126d6bb.png">

**schets 2**

<img width="338" alt="Schermafbeelding 2023-04-03 om 12 13 13" src="https://user-images.githubusercontent.com/112856019/229480739-c7427344-3b66-4afd-ab86-ec24a2b5bc53.png">

**schets 3**

<img width="335" alt="Schermafbeelding 2023-04-03 om 12 13 51" src="https://user-images.githubusercontent.com/112856019/229480888-6f17d1af-9204-42e9-853e-e377c63957be.png">

**schets 4**

<img width="338" alt="Schermafbeelding 2023-04-03 om 12 14 18" src="https://user-images.githubusercontent.com/112856019/229480985-bcea3987-d061-44a8-81e9-c67f0887fd64.png">

Na tijdje brainstormen heb ik de idee om een spotify playlist te maken en die heb ik ook verwerkt.
IK heb een mobile versie geschetst en een desktop versie.

<img width="393" alt="Schermafbeelding 2023-04-03 om 12 17 42" src="https://user-images.githubusercontent.com/112856019/229481755-1e97529a-0caf-404a-a544-3aca003356bb.png">



# Bouwen 👩🏾‍💻
**Dit project is gemaakt met Node, Express, EJS.**
Ik heb eerst in de terminal node geïnstalleerd doormiddel van npm Install.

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

In de index.ejs heb ik de members toegevoegd van Squad c met `  <% squad.members.forEach(member => { %>` 
ik heb de members avatar toegevoegd doormiddel van`  <% if (member.avatar) { %> ` stel een member had geen avatar heb ik ook een placeholder toegevoegd 
``` node
     <% if (member.avatar) { %>
              <img src="<%= member.avatar %>" alt="De avatar van <%= member.name %>" />
               <% }else{ %>
                <img src="/placeholder.jpg" alt="Placeholder avatar" />
                <% } %>
```

```node
Met een link heb ik verzenden naar de andere squads
  <a href="/?squad=squad-b-2022">
                    <span class="fa fas fa-heart"></span>
                    <span>Squad B</span
```

**Met een a href verwijs ik naar de member hun repo/visietekaart**

```node
<a href="<%= member.website %>"><i class="fa fa-play-circle"></i></a>

```
**Mappenstructuur**

Ik ben de bouwfase begonnen met het maken van een goede mappenstructuur. Hierbij was het van belang dat de folders goed ingedeeld zijn, zoals de public folder met de assets, styling en scripts.

In de partials map die je kan vinden in views zitten head.ejs en footer.ejs.
In de public map zitten de img en style.css.

<img width="100" alt="Schermafbeelding 2023-04-03 om 12 24 27" src="https://user-images.githubusercontent.com/112856019/229483377-cdfb4d06-748d-4c6b-b16c-5d56070ceeb8.png">

# Integreren 🖊️
Mijn website staat live op cyclic:
>https://proud-gown-crow.cyclic.app

# Testen 🧪
**Ik heb een lighthouse test gedaan resultaat was:91%**

<img width="528" alt="Schermafbeelding 2023-04-03 om 12 02 45" src="https://user-images.githubusercontent.com/112856019/229478235-e0aa9172-cb50-4957-838d-3a96622e8f39.png">

# Wrap up⚙️
Na de wrap-up hebben wij besloten als team (Michelle, Jalal en Maika) om wat dingen samen te voegen in de pagina qua filteropties. Michelle heeft haar filter met de ambities en Jalal de filter met skill level toegoevoegd en ook nog gewerkt aan de styling daarvan. 
Ik wou een pagina maken waar al de geliked members zou komen alleen het werkte niet ik wou ook dezelfde idee toepassen op mijn website maar helaas.