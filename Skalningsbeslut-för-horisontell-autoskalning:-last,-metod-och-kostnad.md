# 📈 Horisontell autoskalning via Azure App Service

## Skalningsbeslut

Backend ska använda horisontell autoskalning via Azure App Service.

---

## Motivering

Horisontell autoskalning valdes eftersom det:

* möjliggör hög tillgänglighet
* hanterar varierande belastning automatiskt
* minskar behovet av manuell drift
* stödjer molnbaserad arkitektur
* möjliggör kostnadseffektiv drift genom dynamisk resursanvändning

---

## Syfte

Horisontell autoskalning används för att säkerställa att backend-API:et kan hantera varierande belastning utan att påverka:

* svarstider
* tillgänglighet
* stabilitet
* användarupplevelse

Skalningen sker automatiskt genom att flera instanser av backend-applikationen startas vid hög belastning och minskas när belastningen sjunker.

---

# 🖥 Plattform

Backend hostas i:

Microsoft

Autoskalning konfigureras via Azure App Service Plan och Azure Monitor-regler.

---

# Skalningsmodell

Systemet använder:

```text id="x2e7a8"
Horisontell autoskalning
(scale out / scale in)
```

Det innebär att:

* fler App Service-instanser startas vid hög belastning
* instanser tas bort när belastningen minskar
* ingen manuell skalning krävs vid normala belastningstoppar

---

# Min- och maxinstanser

## Produktionsmiljö

| Inställning   | Värde |
| ------------- | ----- |
| Min instanser | 1     |
| Max instanser | 2     |

---

## Motivering

### Minst 1 instans

En instans används som standard eftersom systemet är ett skolprojekt med låg belastning och få samtidiga användare.

---

### Max 2 instanser

Maxgränsen används för att:

* kontrollera kostnader
* hantera tillfälliga belastningstoppar
* möjliggöra enkel horisontell skalning vid behov

---

# Skalningsregler

Autoskalning baseras på belastningsmetrics från Azure Monitor.

## Uppskalning

| Metric            | Tröskel           | Åtgärd     |
| ----------------- | ----------------- | ---------- |
| CPU-användning    | > 70% i 5 minuter | +1 instans |
| Minnesanvändning  | > 75% i 5 minuter | +1 instans |
| HTTP Queue Length | > 50 requests     | +1 instans |

---

## Nedskalning

| Metric            | Tröskel            | Åtgärd     |
| ----------------- | ------------------ | ---------- |
| CPU-användning    | < 40% i 15 minuter | -1 instans |
| HTTP Queue Length | < 10 requests      | -1 instans |

---

# Skalningshastighet

## Uppskalning

Ny instans startas normalt inom:

```text id="0azgki"
1–5 minuter
```

beroende på:

* App Service-plan
* region
* aktuell belastning

---

## Nedskalning

Nedskalning sker gradvis över:

```text id="s7o08r"
10–20 minuter
```

för att undvika instabilitet och onödiga omstarter.

---

# Belastningsnivåer

## Normal belastning

| Scenario     | Belastning                 |
| ------------ | -------------------------- |
| Normal drift | 5–15 samtidiga användare   |
| AI-anrop     | 2–5 samtidiga AI-sessioner |

Normal belastning förväntas hanteras av:

```text id="my7f7l"
1 App Service-instans
```

---

## Hög belastning

| Scenario            | Belastning                                  |
| ------------------- | ------------------------------------------- |
| Demo / presentation | 20–25 samtidiga användare                   |
| Peak-trafik         | Många samtidiga API-anrop under kort period |

Vid hög belastning kan backend skala upp till:

```text id="9r9v2g"
2 instanser
```

---

# Lastbalansering

Lastbalansering mellan instanser hanteras automatiskt av Azure App Service.

Trafik distribueras jämnt mellan aktiva instanser för att:

* minska belastning per instans
* förbättra svarstider
* öka tillgänglighet

---

# Krav för horisontell skalning

För att autoskalning ska fungera korrekt måste backend vara:

```text id="v59j6r"
Stateful AI-stödd backend (med externt hanterad session/state)
```

Det innebär att:

* användarsessioner och AI-kontext behöver kunna bevaras mellan instanser
* state får inte vara bundet till en enskild App Service-instans
* AI-konversationer lagras externt (t.ex. i databas eller cache)
* instanser ska kunna startas och stoppas utan att pågående konversationer förloras
* skalning ska inte påverka kontinuiteten i AI-dialoger

För att möjliggöra detta används central lagring för AI-state, vilket gör att flera instanser kan dela samma konversationshistorik och fortsätta dialogen oberoende av vilken instans som hanterar requesten.

---

# Kostnadsbedömning

Exempel baserat på:

```text id="h87j17"
Azure App Service Standard (S1)
```

| Antal instanser | Uppskattad kostnad     |
| --------------- | ---------------------- |
| 1 instans       | ~700–1 000 SEK/månad   |
| 2 instanser     | ~1 400–2 000 SEK/månad |

Kostnaden påverkas av:

* region
* belastning
* antal aktiva timmar
* vald App Service-plan

---

# Övervakning

Autoskalning och belastning övervakas via:

Azure Monitor

samt

Application Insights

Övervakade metrics:

* CPU-användning
* minnesanvändning
* antal requests
* svarstider
* antal instanser
* failed requests