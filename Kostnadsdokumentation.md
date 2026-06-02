Här är den kompletta uppdaterade rapporttexten med:

* Faktiska Azure-kostnader från er miljö
* Realistisk estimerad kostnad baserad på resurserna
* Endast Development och Production
* Affärscase med 200 användare
* Kursavgift 400 kr per deltagare
* Uppdaterad slutsats

# Kostnadsanalys och affärscase

## Syfte

Syftet med denna analys är att uppskatta den förväntade driftskostnaden för den framtagna Azure-baserade utbildningsplattformen samt jämföra denna med den faktiska kostnaden som uppmätts i Azure-miljön.

---

## Estimerad månadskostnad

Den estimerade kostnaden baseras på den framtagna målarkitekturen samt nuvarande användning av Azure-resurser. Uppskattningen tar hänsyn till att vissa tjänster, såsom Azure OpenAI, Service Bus, Azure Functions och övervakningstjänster, förväntas användas mer när systemet tas i full drift.

| Azure-resurs                              | Funktion                    | Estimerad kostnad/månad |
| ----------------------------------------- | --------------------------- | ----------------------: |
| Azure App Service                         | Backend och API             |                  700 kr |
| Azure Front Door                          | CDN och global distribution |                  350 kr |
| Azure Virtual Network & Private Endpoints | Säker nätverkskommunikation |                  250 kr |
| Azure SQL Database                        | Relationsdatabas            |                  150 kr |
| Azure DNS                                 | DNS-hantering               |                   20 kr |
| Azure Blob Storage                        | Fil- och videolagring       |                   25 kr |
| Azure OpenAI                              | AI-funktionalitet           |                  100 kr |
| Azure Monitor & Application Insights      | Loggning och övervakning    |                   50 kr |
| Azure Key Vault                           | Hantering av hemligheter    |                    5 kr |
| Azure Service Bus                         | Asynkrona meddelanden       |                   20 kr |
| Azure Functions                           | Bakgrundsjobb               |                   10 kr |
| **Totalt**                                |                             |      **1 680 kr/månad** |

Den estimerade kostnaden representerar en normal driftssituation där samtliga planerade Azure-tjänster används enligt den framtagna arkitekturen. I löpande drift kan kostnaden därför uppskattas till cirka 1 700 kr per månad.

---

## Faktisk månadskostnad

Faktisk kostnad har hämtats från Azure Cost Management och baseras på de senaste 30 dagarnas förbrukning.

### Kostnad per miljö

| Miljö       |    Faktisk kostnad |
| ----------- | -----------------: |
| Development |             961 kr |
| Production  |             283 kr |
| **Totalt**  | **1 244 kr/månad** |

Genomsnittlig kostnad per dag:

41,46 kr/dag

Prognostiserad månadskostnad:

1 244 kr/månad

### Fördelning mellan miljöer

| Miljö       | Andel av total kostnad |
| ----------- | ---------------------: |
| Development |                   77 % |
| Production  |                   23 % |

Utvecklingsmiljön står för den största delen av kostnaden, vilket är vanligt under utvecklingsfasen då nya funktioner utvecklas, testas och verifieras. Produktionsmiljön har i nuläget en relativt låg belastning och därmed lägre driftskostnader.

---

## Faktisk kostnad per Azure-tjänst

För att identifiera vilka resurser som driver kostnaderna har kostnaderna analyserats per Azure-tjänst.

| Azure-tjänst          | Faktisk kostnad |
| --------------------- | --------------: |
| Azure App Service     |          674 kr |
| Azure Front Door      |          283 kr |
| Azure Virtual Network |          239 kr |
| Azure SQL Database    |           43 kr |
| Azure DNS             |           16 kr |
| Azure Blob Storage    |            1 kr |
| Azure OpenAI          |            1 kr |
| Azure Monitor         |            0 kr |
| Azure Key Vault       |            0 kr |
| Azure Service Bus     |            0 kr |
| Azure Functions       |            0 kr |

Analysen visar att Azure App Service, Azure Front Door och Virtual Network står för merparten av de nuvarande driftkostnaderna.

---

## Jämförelse: Faktisk vs Estimerad kostnad

| Typ               |  Kostnad |
| ----------------- | -------: |
| Estimerad kostnad | 1 680 kr |
| Faktisk kostnad   | 1 244 kr |
| Avvikelse         |   436 kr |

Den faktiska kostnaden är cirka 26 % lägre än den estimerade kostnaden.

### Orsaker till avvikelsen

* Plattformen befinner sig fortfarande i utvecklings- eller MVP-fas.
* Azure OpenAI används ännu i mycket begränsad omfattning.
* Azure Service Bus och Azure Functions används ännu inte i någon större utsträckning.
* Begränsad mängd lagrad data och videomaterial.
* Relativt låg användartrafik i produktionsmiljön.

Skillnaden mellan faktisk och estimerad kostnad bedöms därför vara naturlig och förväntas minska när systemet tas i full drift.

---

## Affärscase

För att illustrera kostnadseffektiviteten används ett exempel med 200 användare.

### Kostnad per användare

Faktisk månadskostnad:

1 244 kr

Antal användare:

200 st

Kostnad per användare:

1 244 / 200 = 6,22 kr per användare och månad

### Exempel på intäkt

Om utbildningsplattformen används för kurser med en avgift på 400 kr per deltagare:

200 användare × 400 kr = 80 000 kr

### Driftkostnadens andel av intäkten

1 244 / 80 000 = 1,56 %

Det innebär att driftkostnaden motsvarar cirka 1,56 % av den potentiella intäkten.

### Bedömning

Även vid ett relativt lågt användarantal på 200 användare är driftskostnaden låg i förhållande till den potentiella intäkten. Plattformen bedöms därför vara ekonomiskt hållbar och har goda möjligheter att skala till fler användare utan att driftkostnaderna ökar i samma takt som intäkterna.

---

## Slutsats

Den framtagna Azure-arkitekturen bedöms vara kostnadseffektiv och skalbar. Den faktiska kostnaden uppgår idag till cirka 1 244 kr per månad, medan den estimerade kostnaden vid normal drift uppskattas till cirka 1 680 kr per månad.

Analysen visar att merparten av dagens kostnader återfinns i utvecklingsmiljön, vilket är förväntat under projektets utvecklingsfas. Samtidigt används flera av de planerade Azure-tjänsterna ännu inte fullt ut, vilket förklarar skillnaden mellan faktisk och estimerad kostnad.

Den faktiska kostnaden motsvarar cirka 6,22 kr per användare och månad vid 200 användare, vilket visar att Azure-plattformen erbjuder en kostnadseffektiv lösning med goda möjligheter till framtida skalning. Driftkostnaden motsvarar endast cirka 1,56 % av den potentiella intäkten, vilket indikerar att lösningen är ekonomiskt hållbar och väl lämpad för fortsatt tillväxt.

Den här versionen är konsekvent med de kostnadsdata du hämtat från Azure och lämpar sig väl för en LIA-, projekt- eller examensrapport.