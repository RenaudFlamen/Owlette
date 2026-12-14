[← Terug naar hoofdpagina](../README.md)

# Discovery

## Doelstellingen

Nog even een ontwerp afwerken, een laatste mail beantwoorden en dan pauze nemen. Maar wanneer is dat werk eigenlijk af? Binnen *Rethink the Desk* wilden we achterhalen waarom mensen die vaker willen pauzeren toch aan hun bureau blijven zitten.

> **Hoe kunnen we computerwerkers helpen om hun zelfgekozen pauzes daadwerkelijk te nemen op een moment dat past bij hun werk?**

- Hoe vaak onderbreken mensen hun werk en vinden ze dat voldoende?
- Wanneer lukt het om pauze te nemen en waarom stellen mensen een pauze uit?
- Wat is er bekend over het effect van korte pauzes op vermoeidheid en concentratie?
- Hoe stimuleren bestaande oplossingen pauzes en waar kan een fysiek product met software iets toevoegen?

## Materiaal & methoden

### Pauzegewoontes verkennen

Het [onderzoeksprotocol](https://github.com/RenaudFlamen/PauzeBuddy/blob/main/reports%20and%20protocols/Discovery%20-%20protocol.pdf) voorzag drie gesprekken van 15 tot 20 minuten met mensen die regelmatig aan een bureau werken. De vragen gingen over hun werkritme, concrete momenten waarop ze een pauze uitstelden en wat ze al hadden geprobeerd om vaker te stoppen.

Voor deze verkenning voerden we 3 interviews uit. We vergeleken per profiel de gewenste pauzes met wat er tijdens een werkdag gebeurt. Zo konden we mogelijke drempels formuleren om later bij gebruikers te toetsen.

### Benchmarking en deskresearch

Met zoektermen als *work break reminder* en *desk timer* zochten we naar bestaande oplossingen. We vergeleken tien producten op basis van hun werking. Daarbij keken we hoe ze een pauze aankondigen en welke handeling de gebruiker daarna nog moet uitvoeren.

Voor de deskresearch zochten we op *pauzes tijdens beeldschermwerk* en *microbreaks and concentration*. We verzamelden tien bronnen en bekeken per bron het onderzoekstype, de omvang van de steekproef en de relevantie voor bureauwerk.

## Resultaten

### Waarom schuift een pauze op?

| Profiel | Wat gebeurt er tijdens het werk? | Wanneer lukt pauzeren wel? |
| --- | --- | --- |
| **Jonas**, 30 jaar, grafisch ontwerper | Werkt soms drie uur door. Pas achteraf merkt hij dat zijn schouders gespannen zijn en zijn concentratie afneemt. | Koffie halen zorgt voor een natuurlijke onderbreking. |
| **Lotte**, 42 jaar, administratief medewerker | Klikt op drukke dagen haar timer weg. Ook tijdens een pauze beantwoordt ze soms nog berichten. | Ze stopt makkelijker wanneer een collega ook pauze neemt. |
| **Milan**, 23 jaar, student en programmeur | Is tevreden met zijn ritme en vreest dat een vaste onderbreking hem uit zijn concentratie haalt. | Hij staat tussendoor spontaan op, zonder dat zelf een pauze te noemen. |

> *“Als ik goed bezig ben, werk ik liever door.”*  
> — Milan

Jonas en Lotte willen allebei vaker stoppen. Bij Jonas gaat de tijd ongemerkt voorbij. Lotte ziet de melding wel, maar beslist op dat moment om door te werken. Dat verschil is belangrijk voor ons ontwerp. Een duidelijker signaal kan Jonas helpen, terwijl Lotte vooral ruimte nodig heeft om haar werk af te ronden.

### Wat bieden bestaande oplossingen?

| Werking | Benchmarks | Wat doet de gebruiker? |
| --- | --- | --- |
| Herinneren en begeleiden | Workrave, Stretchly, Moova | Reageert op een melding of volgt een oefening. |
| Tijd zichtbaar maken | Time Timer MOD, Timeqube, Luxafor Pomodoro | Ziet aan een schijf, kleur of tijdsaanduiding hoe lang een werkblok nog duurt. |
| Een fysieke handeling aan een activiteit koppelen | TIMEFLIP2, Ticktime Cube, LINAK DPG1C | Draait een timer of bedient het bureau om van activiteit of houding te wisselen. |
| Schermgebruik beperken | Brick | Tikt de telefoon tegen een fysiek object om geselecteerde apps te blokkeren. |

De vergelijking bracht ons bij het moment tussen **een melding opmerken en het werk neerleggen**. Een timer maakt duidelijk wanneer het tijd is om te stoppen. Hoe de gebruiker een lopende taak kan afronden en daarna ook echt pauze neemt, blijft vaak aan de gebruiker zelf over.

### Wat weten we uit onderzoek?

In een Belgische bevraging van Partena Professional en iVox (2026, 8 oktober) bij 1.000 werknemers gaf **40,2%** aan regelmatig een pauze over te slaan door werkdruk.

Een meta-analyse van Albulescu et al. (2022) over 22 studies koppelt korte pauzes aan meer energie en minder vermoeidheid. Een verbetering van de werkprestaties kwam niet bij alle taken naar voren. Ook bij de overige bronnen hielden we rekening met kleine steekproeven en mogelijke commerciële belangen.

Het [onderzoeksrapport](https://github.com/RenaudFlamen/PauzeBuddy/blob/main/reports%20and%20protocols/Discovery%20-%20protocol.pdf) bevat de profielen, productfoto’s, beschrijvingen en alle bronnen.

## Conclusies & implicaties

We richten ons op mensen die tijdens computerwerk **zelf vaker willen pauzeren, maar moeite hebben om te stoppen**. Voor Pauzebuddy willen we een fysieke vooraankondiging combineren met een digitale onderbreking. Zo krijgt de gebruiker al vóór de pauze de kans om een taak af te ronden.

<p align="center">
    <img src="../img/pauzemoment.png">



| Inzicht | Voorlopige ontwerpkeuze |
| --- | --- |
| De behoefte aan pauzes verschilt per persoon. | De gebruiker stelt zelf de frequentie en duur van pauzes in. |
| Een taak afwerken kan langer duren dan gepland. | Kondig de pauze vooraf aan en beperk het uitstel. |
| Een gesprek of vergadering is een ongeschikt moment om te stoppen. | Stel de onderbreking uit tot na het gesprek. |

Deze keuzes vormen de basis voor de [design requirements](design_requirements.md). In de [volgende fase](definition.md) onderzoeken we hoe de fysieke en digitale signalen eruit moeten zien. Met een prototype willen we vervolgens nagaan of gebruikers een verplichte onderbreking aanvaarden en of de combinatie beter werkt dan een pauzeapp alleen. 
we stelden ook een quick and dirty storybord op om de interactie met het product duidelijk te maken, en hierop kunnen we verder bouwen in de volgende ontwerpfasen.


<p align="center">
    <img src="../img/storyboard_discovery.png">


## Bronvermelding

Albulescu, P., Macsinga, I., Rusu, A., Sulea, C., Bodnaru, A., & Tulbure, B. T. (2022). “Give me a break!” A systematic review and meta-analysis on the efficacy of micro-breaks for increasing well-being and performance. *PLOS ONE, 17*(8), Article e0272460. https://doi.org/10.1371/journal.pone.0272460

Partena Professional. (2026, 8 oktober). *Vier op de tien werknemers slaan regelmatig hun pauze over wegens werkdruk*. https://www.partena-professional.be/nl/nieuws/vier-op-de-tien-werknemers-slaan-regelmatig-hun-pauze-over-wegens-werkdruk



[← Methodologie](methodologie.md) · [Definition →](definition.md)
