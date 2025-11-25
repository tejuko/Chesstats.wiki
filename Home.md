# Wiki Tess Kollof
## week 1
Ik heb in deze week oefeningen uit week 0 gemaakt, ik ben nog niet zo goed in coderen maar ik vind het wel leuk... tot nu toe. Dus dit waren wel goeie oefeningen om mee te beginnen maar ik vind het wel moeilijk. Ik moet zelf nog wel wat bij spijkeren. Verder heb ik onderzoek gedaan naar API's om inspiratie op te doen.

## week 2
Ik heb in deze week mijn API gekozen. Ik heb voor de chess.com API gekozen omdat ik in mijn vrije tijd wel eens schaak en mijn vader een enorme schaak fanaat is. Ik wou daarom een dashboard maken voor chess.com waarin spelers hun scores met elkaar konden vergelijken. Ik had via Figma ook alvast een design gemaakt die ik van plan ben om na te maken met code. Ook hebben we deze week svelte geïnstalleerd waar ik nog nooit eerder van heb gehoord dus dit was wel even wennen want ik ben gewend om gewoon lekker vanilla in een aparte html, css en js file te werken maar nu is alles in een. Wel enorm handig maar wel even wennen. 
| ![](https://github.com/user-attachments/assets/6e3b0aac-d157-4640-b578-dfabac4ccacb) | ![](https://github.com/user-attachments/assets/75b36a3a-a6c0-499e-a4ff-28e090597242) |
|---|---|

## week 3
Tijdens deze week hebben we veel uitleg over d3 gekregen en wat alle mogelijkheden hiervan zijn.

## week 4
In deze week hebben we veel zelfstudie gedaan dus ik heb vooral veel gecodeerd in de les om mijn site te verbeteren. Ook heb ik aandacht besteed aan de layout van mijn site en welke statistieken ik wil weergeven. Dit zijn de gamemodes, statistieken van het jaar per maand, een klassement per gamemode en een vergelijkingstool om je scores met bijvoorbeeld je beste vriend te vergelijken. Ook heb ik na tips bij het inlogscherm de 3 beste schakers toegevoegd zodat iemand zonder account of geen scores kan kijken hoe het dashboard eruit ziet van iemand die vrijwel elke dag schaakt.

## week 5
In deze week hebben we peer feedback gekregen en een code review gedaan. Ik ben zeker wat opgeschoten met de peerfeedback. Ik heb feedback gekregen van Vera; De gamemodes waren verwarrend, dus die moet ik nog verbeteren met uitleg over hoe de game mode werkt, en überhaupt dat het gamemodes zijn. Ik heb op basis van deze feedback een tooltip toegevoegd bij de gamemodes met een korte uitleg over wat de game mode inhoud, en van Kaylee kreeg ik feedback over het klassement, want soms staan de gebruikers er niet tussen en dan was haar idee om een rij toe te voegen met +99, dit vond ik een top idee en heb ik toen meteen toegepast. Verder kreeg ik feedback op mn code van Juriën en Reuben, maar ze hadden er niet veel op aan te merken, alleen dat ik misschien nog iets meer comments kan toevogen. Verder hebben ik mijn site gedeployed via vercel wat na wat moeite is gelukt. Iets klopte niet met mn Header component dus ik heb deze hernoemd naar Navbar en zo overal aangepast en toen werkte hij gelukkig wel.

## week 6

# Onderzoek Chess Dashboard

## Onderzoeksvraag
**Onderzoeksvraag:**  
Hoe kan een Chess Dashboard ontworpen worden om spelers effectief inzicht te geven in hun prestaties en statistieken, en welke ontwerpkeuzes dragen het meest bij aan gebruiksvriendelijkheid en begrijpelijkheid?

---

## Methode (Research through Design)

1. **Ontwerp & Iteratie**  
   - Eerst is er een prototype van het dashboard gemaakt in Figma, met verschillende secties: gamemodes, maandelijkse statistieken, klassementen en vergelijkingstool.  
   - Het prototype is vertaald naar een werkend webdashboard met Svelte en D3 voor grafieken.  
   - Tijdens het bouwen zijn er meerdere iteraties gedaan:  
     - Toevoegen van tooltips bij gamemodes  
     - Verbeteren van de layout van klassementen  
     - Vooraf ingestelde voorbeeldgebruikers toegevoegd voor bezoekers zonder account  

2. **Observatie & Feedback**  
   - Peer feedback van klasgenoten (gebruikers) werd verzameld over begrijpelijkheid en gebruiksvriendelijkheid.  
   - Feedback werd toegepast in een nieuwe ontwerpversie (bijv. +99-rij in het klassement, tooltip uitleg gamemodes).  
   - Het effect van elke ontwerpkeuze werd geëvalueerd door te observeren hoe snel en correct peers de statistieken konden interpreteren.  

3. **Reflectie**  
   - Analyse van welke elementen goed werkten en welke verbetering nodig hadden.  
   - Bijvoorbeeld: tooltips hielpen onervaren gebruikers, maar gamemodes bleven soms verwarrend.  
   - Visuele aantrekkelijkheid werd meegenomen als belangrijk ontwerpcriterium.  

---

## Resultaat

| Ontwerpelement | Feedback van peers | Gevolg voor iteratie |
|----------------|-----------------|-------------------|
| Gamemodes | Soms onduidelijk | Toevoegen van tooltips met korte uitleg |
| Klassement | Soms ontbraken de gebruikers | +99-rij toegevoegd om overzicht te behouden |
| Inlogscherm | Bezoekers zonder account konden niet inloggen | Vooraf ingestelde voorbeeldgebruikers toegevoegd |
| Grafieken | Visueel aantrekkelijk en informatief | Layout en kleuren behouden, kleine verbeteringen in labels |

**Observaties:**  
- Iteratieve verbeteringen leidden tot een dashboard dat gebruiksvriendelijker werd.  
- Peer feedback was cruciaal om ontwerpbeslissingen te onderbouwen.  
- Visuele en interactieve elementen hielpen zowel ervaren als onervaren spelers om sneller statistieken te begrijpen.

---

## Conclusie

Het Research through Design-proces heeft geleid tot een Chess Dashboard dat effectief inzicht geeft in spelprestaties. Iteratieve feedback van gebruikers zorgde ervoor dat belangrijke ontwerpkeuzes, zoals tooltips en voorbeeldgebruikers, de gebruiksvriendelijkheid sterk verbeterden.  

**Verbeterpunten voor de toekomst:**  
- Meer uitleg en interactieve tutorials voor onervaren gebruikers  
- Eventueel personaliseerbare dashboards voor verschillende gamemodes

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


