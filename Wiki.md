# 📝 Wiki Tess Kollof

## 📅 Week 1
Ik heb in deze week oefeningen uit week 0 gemaakt, ik ben nog niet zo goed in coderen maar ik vind het wel leuk... tot nu toe.  
Dus dit waren wel goeie oefeningen om mee te beginnen maar ik vind het wel moeilijk. Ik moet zelf nog wel wat bijspijkeren. Verder heb ik onderzoek gedaan naar API's om inspiratie op te doen.

---

## 📅 Week 2
Ik heb in deze week mijn API gekozen. Ik heb voor de chess.com API gekozen omdat ik in mijn vrije tijd wel eens schaak en mijn vader een enorme schaak fanaat is.  
Ik wou daarom een dashboard maken voor chess.com waarin spelers hun scores met elkaar konden vergelijken.  

Ik had via **Figma** ook alvast een design gemaakt die ik van plan ben om na te maken met code.  
Ook hebben we deze week **Svelte** geïnstalleerd waar ik nog nooit eerder van had gehoord, dus dit was even wennen.  

| ![](https://github.com/user-attachments/assets/6e3b0aac-d157-4640-b578-dfabac4ccacb) | ![](https://github.com/user-attachments/assets/75b36a3a-a6c0-499e-a4ff-28e090597242) |
|---|---|
| Figma schets | Grafische layout dashboard |

---

## 📅 Week 3
Tijdens deze week hebben we veel uitleg over **D3.js** gekregen en wat alle mogelijkheden hiervan zijn.

---

## 📅 Week 4
In deze week heb ik veel zelfstudie gedaan en vooral veel gecodeerd in de les om mijn site te verbeteren.  
Aandachtspunten waren:  
- 🕹️ Gamemodes  
- 📈 Statistieken per maand  
- 🏆 Klassement per gamemode  
- 🔍 Vergelijkingstool  

Na tips bij het inlogscherm heb ik de **3 beste schakers** toegevoegd zodat iemand zonder account kan zien hoe het dashboard eruit ziet.

---

## 📅 Week 5
In deze week hebben we peer feedback gekregen en een code review gedaan.  

**Feedback & acties:**  
- Vera: gamemodes waren verwarrend → tooltip toegevoegd  
- Kaylee: klassement mist soms gebruikers → +99-rij toegevoegd  
- Juriën & Reuben: weinig opmerking, alleen meer comments → toegepast  
- Deployment via Vercel → Header component hernoemd naar **Navbar**  

---

## 📅 Week 6

---

# 🔧 Technisch Onderzoek: Client-side vs Server-side API Data

## ❓ Onderzoeksvraag
- Na het afronden van mijn Chess Dashboard heb ik onderzocht welke aanpak het beste past bij dit project:  
  - API-data ophalen aan de **client-side** of **server-side**  
  - Data opslaan aan de **client-side** (Svelte stores) of **server-side** (cache/server)  
- Doel: beoordelen of mijn gekozen implementatie (**client-side fetches + stores**) technisch optimaal is en welke alternatieven mogelijk zouden zijn geweest.

---

## ⚙️ Methode van onderzoek
- **📚 Oriëntatie**
  - Documentatie gelezen over:
    - Client-side fetches in Svelte
    - Server-side `load()` functies in SvelteKit
    - API-endpoints en server caching
  - Best practices bekeken voor performance, betrouwbaarheid en onderhoud
- **🧪 Analyse van het project**
  - Huidige aanpak:
    - Client-side fetches in componenten
    - Data opgeslagen in Svelte stores
  - Geen backend, geen server-side caching of eigen endpoints
- **⚡ Vergelijking van alternatieven**
  - Client-side ophalen + client-side opslag
  - Server-side ophalen + server-side opslag
  - Server-side endpoint + server caching

---

## 🔍 Analyse van mogelijkheden

### 🖥️ Client-side fetch + stores (huidige implementatie)
- Dit is wat ik momenteel gebruik in het project
- **Voordelen**
  - Simpel en snel te implementeren
  - Data direct beschikbaar in de frontend
  - Svelte stores maken state-management overzichtelijk
- **Nadelen**
  - Elke gebruiker haalt zelf data op → meer requests naar Chess.com API
  - Kans op rate-limiting bij veel bezoekers
  - Geen centrale caching → data wordt telkens opnieuw opgehaald
- **Conclusie**
  - Voor het huidige project werkt dit prima omdat:
    - De API openbaar is
    - Data maximaal 1x per 12 uur vernieuwt
    - Het aantal gebruikers beperkt is
  - Bij toekomstige uitbreiding zou een andere aanpak efficiënter zijn omdat deze manier voor zwaardere statistieken minder efficiënt is

---

### ⚙️ Server-side ophalen + server-side opslag
- **Voordelen**
  - Data beschikbaar voordat de pagina rendert → snellere ervaring
  - Mogelijkheid tot caching → minder belasting op de API
  - Betrouwbaarder bij grotere datasets
  - Betere foutafhandeling
- **Nadelen**
  - Extra code en onderhoud
  - Hosting/uptime vereist
  - Extra backend nodig → meer complexiteit
- **Conclusie**
  - Technisch efficiënter, maar overkill voor dit project

---

### 🛠️ Eigen API-endpoint + server caching
- **Voordelen**
  - Server als tussenlaag → client doet minder fetches
  - Data kan centraal worden opgeslagen en verwerkt
  - Perfect voor veelgebruikte of grote datasets
- **Nadelen**
  - Extra code en onderhoud
  - Server moet beschikbaar zijn (hosting/uptime)
- **Conclusie**
  - Niet nodig voor dit project, maar handig voor toekomstige uitbreiding

---

## 📊 Resultaten vergelijking

| Methode                       | Snelheid        | Betrouwbaarheid | Moeilijkheid | Past bij project |
|--------------------------------|----------------|----------------|--------------|-----------------|
| 🖥️ Client-side fetch + stores   | ⭐ Goed         | ⭐ Voldoende    | ⭐ Laag       | ✔ Ja            |
| ⚙️ Server-side load + cache     | ⭐⭐ Zeer goed   | ⭐⭐ Zeer goed  | ⭐⭐ Gemiddeld | ❌ Overkill     |
| 🛠️ API-endpoint + caching       | ⭐⭐ Zeer goed   | ⭐⭐ Zeer goed  | ⭐⭐⭐ Hoog    | ❌ Niet nodig   |

---

## 🧠 Conclusie
- Ik laat met het technisch onderzoek zien dat mijn gekozen aanpak (**client-side fetches + stores**) **goed past bij dit project**:
  - De API is openbaar en rate-limits vormen geen probleem
  - Data hoeft niet vaak vernieuwd te worden
  - Svelte stores maken state-management overzichtelijk
- Voor toekomstige uitbreidingen of bij meer gebruikers zou **server-side ophalen of caching** een betere keuze zijn
- Voor grote datasets of veelgebruikte statistieken kan een eigen endpoint nuttig zijn

---

# 💡 Begrippenlijst: Client-side vs Server-side

## 🖥️ Client-side
- De “client” is de browser van de gebruiker.
- **Client-side code** draait direct in de browser.
- Voorbeelden:
  - Data ophalen via `fetch` in een component
  - Interactieve elementen in Svelte zoals sliders, buttons, grafieken
- **Voordelen:**
  - Snelle feedback voor gebruiker
  - Direct zichtbaar wat er gebeurt
- **Nadelen:**
  - Elke gebruiker haalt zelf data op → meer requests
  - Beperkte cachingmogelijkheden
  - API-sleutels kunnen niet veilig bewaard worden

## ⚙️ Server-side
- De “server” is de computer die de website of applicatie host.
- **Server-side code** draait op de server voordat de pagina naar de browser gaat.
- Voorbeelden:
  - Data ophalen via `load()` in SvelteKit
  - Eigen API-endpoints die data verwerken en terugsturen
- **Voordelen:**
  - Sneller voor gebruiker omdat data klaar is bij pagina-load
  - API-sleutels veilig, centrale caching mogelijk
- **Nadelen:**
  - Extra complexiteit
  - Vereist hosting/uptime

## 🔄 API data ophalen
- Het proces waarbij de applicatie data opvraagt bij een externe service, zoals de Chess.com API.
- Kan zowel **client-side** als **server-side** gebeuren.

## 📦 Data opslaan (stores)
- **Stores** zijn een manier om data op te slaan en te delen tussen componenten in Svelte.
- Client-side stores slaan tijdelijk data op in de browser.
- Server-side opslag kan gebruikt worden voor caching of grote datasets.


---

## 📚 Bronnen
- SvelteKit – [Data Loading](https://kit.svelte.dev/docs/load)  
- SvelteKit – [Endpoints](https://kit.svelte.dev/docs/routing#endpoints)  
- MDN Web Docs – [Client vs Server](https://developer.mozilla.org/en-US/docs/Learn/Server-side)  
- Chess.com API – [Published-Data API](https://www.chess.com/news/view/published-data-api)  
- Artikelen over API caching & performance (Smashing Magazine, web.dev)

---

# 🔍 Onderzoek Chess Dashboard

## ❓ Onderzoeksvraag
**Onderzoeksvraag:**  
Hoe kan een Chess Dashboard ontworpen worden om spelers effectief inzicht te geven in hun prestaties en statistieken, en welke ontwerpkeuzes dragen het meest bij aan gebruiksvriendelijkheid en begrijpelijkheid?

---

## ⚙️ Methode (Research through Design)

1. **🖌️ Ontwerp & Iteratie**  
   - Prototype gemaakt in Figma met gamemodes, maandstatistieken, klassementen en vergelijkingstool  
   - Omgezet naar een werkend dashboard met Svelte + D3  
   - Iteraties:
     - 🛠️ Toevoegen van tooltips bij gamemodes  
     - 🏆 Verbeteren van de layout van klassementen  
     - 👤 Vooraf ingestelde voorbeeldgebruikers toegevoegd  

2. **👀 Observatie & Feedback**  
   - Peer feedback verzameld over begrijpelijkheid en gebruiksvriendelijkheid  
   - Feedback toegepast (bijv. +99-rij, tooltips)  
   - Evaluatie door te observeren hoe snel en correct peers de statistieken konden interpreteren  

3. **💭 Reflectie**  
   - Analyse van wat goed werkte en wat verbeterd kon worden  
   - Tooltips hielpen onervaren gebruikers  
   - Visuele aantrekkelijkheid was belangrijk  

---

## 📊 Resultaat

| Ontwerpelement | Feedback | Iteratie |
|----------------|----------|---------|
| 🕹️ Gamemodes | Soms onduidelijk | Toevoegen van tooltips met korte uitleg |
| 🏆 Klassement | Soms ontbraken de gebruikers | +99-rij toegevoegd |
| 👤 Inlogscherm | Bezoekers zonder account konden niet inloggen | Vooraf ingestelde voorbeeldgebruikers toegevoegd |
| 📈 Grafieken | Visueel aantrekkelijk en informatief | Layout en kleuren behouden, kleine verbeteringen in labels |

**Observaties:**  
- Iteratieve verbeteringen maakten het dashboard gebruiksvriendelijker  
- Peer feedback was cruciaal  
- Visuele en interactieve elementen hielpen zowel ervaren als onervaren spelers  

---

## ✅ Conclusie

Het Research through Design-proces heeft geleid tot een Chess Dashboard dat effectief inzicht geeft in spelprestaties.  
Iteratieve feedback van gebruikers verbeterde de gebruiksvriendelijkheid sterk.  

**Verbeterpunten voor de toekomst:**  
- 💡 Meer uitleg en interactieve tutorials voor onervaren gebruikers  
- 🎛️ Eventueel personaliseerbare dashboards voor verschillende gamemodes  

---

# 📸 Screenshots & Visuals

Deze pagina bevat de belangrijkste visuals van het Chess Dashboard, inclusief Figma-ontwerpen, interface-elementen en onderdelen die tijdens het Research through Design-proces zijn ontwikkeld.

---

## 🎨 Figma Prototype

Een eerste ontwerp van het Chess Dashboard, gemaakt in Figma. Dit prototype vormde de basis voor de layout, kleuren en structuur van de webapplicatie.

| ![](https://github.com/user-attachments/assets/6e3b0aac-d157-4640-b578-dfabac4ccacb) | ![](https://github.com/user-attachments/assets/75b36a3a-a6c0-499e-a4ff-28e090597242) |
|---|---|
| Voorbeeldstructuur dashboard | Grafisch overzicht van statistieken |

---

## 🧩 Gamemode Tooltips

Om gamemodes begrijpelijker te maken voor gebruikers, zijn tooltips toegevoegd met een korte uitleg per mode. En voor de statistieken per maand de data per maand voor win/draw/loss voor als dit moeilijk te lezen is voor de gebruiker en je op deze manier de exacte data kan achterhalen.

### Screenshot
| <img width="500" alt="Screenshot 2025-11-25 221830" src="https://github.com/user-attachments/assets/aeecb591-2890-456b-8cc5-2a37618dd67f" /> | <img width="500" alt="Screenshot 2025-11-25 221845" src="https://github.com/user-attachments/assets/33d3fbd1-7430-4c44-a097-627f56171cb1" /> |
|---|---|


**Waarom dit belangrijk is:**  
Tooltips ondersteunen vooral nieuwe spelers bij het interpreteren van de verschillende schaakmodi.

---

## 🏆 Klassement met +99-rij

In het klassement ontbraken spelers soms omdat ze niet in de top stonden. Daarom is een +99-rij toegevoegd die laat zien dat er meer spelers bestaan dan weergegeven.

### Screenshot
<img width="500" alt="Screenshot 2025-11-25 222250" src="https://github.com/user-attachments/assets/fd0f3e08-421e-4e1d-b296-8aa93f6256e5" />


**Effect:**  
De +99-rij maakt het klassement duidelijker en voorkomt verwarring bij gebruikers.

---

## 👤 Voorbeeldgebruikers

Voor bezoekers die geen eigen chess.com-account invullen, zijn drie voorbeeldgebruikers toegevoegd.  
Hiermee krijgt iedereen direct een indruk van hoe het dashboard werkt.

### Screenshot
<img width="500" alt="Screenshot 2025-11-25 222352" src="https://github.com/user-attachments/assets/cf50e826-c385-41c1-bddd-7ecad93cee81" />


**Voordeel:**  
Verhoogt toegankelijkheid en laat meteen de mogelijkheden van het dashboard zien.

---

## 🔍 Vergelijkingstool

De vergelijkingstool maakt het mogelijk om twee spelers naast elkaar te analyseren.

### Screenshot
|<img width="500" alt="Screenshot 2025-11-25 222456" src="https://github.com/user-attachments/assets/78a88f04-be51-4f7b-b915-e9bebd4f725a" />|<img width="500" alt="Screenshot 2025-11-25 222530" src="https://github.com/user-attachments/assets/7f66d4a7-b929-4277-a258-e9ca7bdd0186" />|<img width="500" alt="Screenshot 2025-11-25 222544" src="https://github.com/user-attachments/assets/0e68bb28-d4ac-4e93-94ed-e6fa2ef14bf1" />|
|---|---|---|

**Wat dit biedt:**  
Een overzichtelijke vergelijking van rating, winstpercentage, gamemode-prestaties en meer.

---

## 📊 Maandelijkse Statistieken (D3 Grafieken)

De maandstatistieken zijn gebouwd met D3 om interactieve en duidelijke visualisaties te maken van spelerprestaties door het jaar heen.

### Screenshot
<img width="500" alt="Screenshot 2025-11-25 222817" src="https://github.com/user-attachments/assets/c4bc860c-2f88-42eb-9e6a-5584c0d166e8" />

**Waarom D3:**  
D3 maakt het mogelijk om data dynamisch, visueel sterk en schaalbaar weer te geven.

---
# 🧠 Design Rationale — Technische Keuze: Vergelijkingstool

## Keuze: Implementatie van een vergelijkingstool voor spelers

### 🔍 Probleem / Context
Het dashboard toont individuele statistieken per speler, maar gebruikers wilden ook de mogelijkheid om **direct twee spelers met elkaar te vergelijken**.  
Zonder een speciale vergelijkingstool moest men alle data handmatig bekijken, wat omslachtig en foutgevoelig is.

### 🎯 Doel van de keuze
- Vergelijkingen tussen spelers direct inzichtelijk maken  
- Snel en overzichtelijk verschillende statistieken naast elkaar tonen  
- Gebruikers een interactieve ervaring bieden  
- Ondersteunen van zowel ervaren als onervaren spelers  

### 💡 Gemaakte keuze
Ik heb besloten een **interactieve vergelijkingstool** te maken die:
- Twee spelers selecteert via een dropdown of invoerveld  
- Belangrijke statistieken naast elkaar toont (rating, winstpercentage, gamemodes)  
- Visuele indicatoren gebruikt om verschillen duidelijk te maken (kleur, iconen)  
- Realtime data ophaalt via de chess.com API en direct bijwerkt

### 🛠️ Hoe dit is toegepast in het project
- Een aparte Svelte-component `Comparison.svelte` is aangemaakt  
- API-data van beide spelers wordt opgehaald en gecombineerd in een vergelijkingsobject  
- Voor elke statistic is een visuele weergave gemaakt, zoals kleine bar charts en percentage-verschillen  
- Tooltips geven extra uitleg over specifieke waarden of gamemodes  
- Layout is responsive, zodat het op desktop en mobiel overzichtelijk blijft  

### ✅ Resultaat van deze keuze
- Gebruikers kunnen eenvoudig twee spelers naast elkaar vergelijken  
- Statistieken zijn direct visueel inzichtelijk en interactief  
- De tool verhoogt de gebruiksvriendelijkheid van het dashboard aanzienlijk  
- Peer feedback gaf aan dat dit één van de meest nuttige features is  

### 📌 Conclusie
De vergelijkingstool is een cruciale feature geworden omdat het:
- Complexe data overzichtelijk maakt  
- Snel inzicht geeft in prestaties van verschillende spelers  
- Interactie en visuele feedback toevoegt aan het dashboard  
- Het dashboard een echt nuttig hulpmiddel maakt voor zowel beginnende als ervaren spelers

---

# 🔗 Linkjes
API link: https://www.chess.com/news/view/published-data-api
ChatGPT: https://chatgpt.com/
Vercel: https://chesstats-a4us.vercel.app/
