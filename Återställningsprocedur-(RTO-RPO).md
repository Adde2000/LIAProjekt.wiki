# 📘 Återställningsprocedur (RTO/RPO)

## 🎯 Syfte

Denna återställningsprocedur beskriver hur systemet återställs vid incidenter för att säkerställa snabb, säker och kontrollerad återgång till normal drift.

Återställningen omfattar scenarier såsom:

* systemfel
* dataförlust
* felaktig deployment
* korruption av data
* driftstörningar i Azure-tjänster
* säkerhetsincidenter

Dokumentet definierar:

* RTO/RPO-mål
* ansvarsfördelning
* återställningsstrategier per komponent
* verifiering efter återställning
* test av återställningsförmåga

---

# 🧭 Systemöversikt

Återställningsarkitekturen bygger på Azure-hanterade tjänster och CI/CD-baserad deployment:

* Azure Static Web Apps (frontend återställning via GitHub Actions)
* Azure App Service (backend rollback och redeployment)
* Azure SQL Database (Point-in-Time Restore)
* Azure Blob Storage (versioning och soft delete)
* Azure Service Bus (kö-återställning och replay)
* Azure Functions (worker-recovery)
* Azure OpenAI (API-återkoppling via backend)
* Azure Key Vault (secret rotation vid incident)
* Azure Monitor & Application Insights (övervakning och loggning)
* GitHub Actions (CI/CD och rollback)

---

# 👥 Ansvarsfördelning

| Område                           | Ansvar                       |
| -------------------------------- | ---------------------------- |
| Infrastruktur och Azure-tjänster | MOV-team                     |
| Incidenthantering                | MOV-team                     |
| Databasåterställning             | MOV-team                     |
| Backend deployment/rollback      | Java-team                    |
| Frontend deployment              | Java-team                    |
| Säkerhetsincidenter              | MOV-team + säkerhetsansvarig |
| Övervakning och larm             | MOV-team                     |

---

# 📊 RTO/RPO Definitioner

## RTO — Recovery Time Objective

Maximal tid systemet får vara otillgängligt innan återställning är genomförd.

## RPO — Recovery Point Objective

Maximal mängd data som får gå förlorad vid incident.

---

# 🎯 RTO/RPO-mål

| Komponent                   | RTO        | RPO      |
| --------------------------- | ---------- | -------- |
| Frontend (Static Web Apps)  | < 30 min   | 0 min    |
| Backend (App Service)       | < 60 min   | 0 min    |
| Azure SQL Database          | < 60 min   | < 5 min  |
| Azure Blob Storage          | < 60 min   | < 15 min |
| Azure Service Bus           | < 30 min   | < 5 min  |
| Azure OpenAI                | < 60 min   | 0 min    |
| CI/CD (GitHub Actions)      | < 60 min   | 0 min    |
| Application Insights / Logs | < 4 timmar | < 15 min |

---

# 🔄 Återställningsstrategi

## 🌐 Frontend (Azure Static Web Apps)

### Återställningsmetod

Frontend återställs via:

* GitHub Actions rollback
* redeployment av senaste stabila release
* cache-invalidering via CDN

### Procedur

1. Identifiera senaste stabila version
2. Initiera rollback i GitHub Actions
3. Verifiera deployment i Azure Static Web Apps
4. Kontrollera:

   * inloggning via Entra ID
   * API-kommunikation
   * routing och SPA-funktionalitet
   * AI-integration
5. Bekräfta full funktionalitet

### RTO/RPO

* RTO: < 30 minuter
* RPO: 0 minuter

---

## 🖥 Backend (Azure App Service)

### Återställningsmetod

* rollback via GitHub Actions
* deployment slots (swap)
* återställning av tidigare version

### Procedur

1. Stoppa felaktig deployment
2. Identifiera stabil release
3. Deploya tidigare version
4. Verifiera:

   * API health endpoints
   * Entra ID autentisering
   * Azure SQL anslutning
   * Service Bus integration
   * Azure OpenAI funktionalitet
5. Övervaka logs i Application Insights

### RTO/RPO

* RTO: < 60 minuter
* RPO: 0 minuter

---

## 🗄 Azure SQL Database

### Återställningsmetod

* Point-in-Time Restore (PITR)
* automatiska backups
* geo-redundant lagring

### Procedur

1. Identifiera incidenttidpunkt
2. Starta PITR-restore
3. Skapa ny databasinstans
4. Uppdatera anslutningssträngar
5. Verifiera:

   * användardata
   * kursdata
   * testresultat
   * AI-konversationer
6. Öppna system för användare

### RTO/RPO

* RTO: < 60 minuter
* RPO: < 5 minuter

---

## 📦 Azure Blob Storage

### Återställningsmetod

* blob versioning
* soft delete
* redundant lagring

### Procedur

1. Identifiera förlorade filer
2. Återställ via version eller soft delete
3. Verifiera:

   * videofiler
   * dokument
   * metadata
4. Kontrollera CDN-cache

### RTO/RPO

* RTO: < 60 minuter
* RPO: < 15 minuter

---

## 📨 Azure Service Bus

### Återställningsmetod

* durable queues
* dead-letter queue
* retry policies

### Procedur

1. Kontrollera kö-status
2. Analysera dead-letter queue
3. Reprocessa meddelanden
4. Starta om Azure Functions workers
5. Verifiera:

   * e-postflöden
   * notifieringar
   * köbearbetning

### RTO/RPO

* RTO: < 30 minuter
* RPO: < 5 minuter

---

## 🤖 Azure OpenAI

### Återställningsmetod

* återanslutning via backend
* fallback via region (framtida stöd)

### Procedur

1. Kontrollera Azure OpenAI status
2. Verifiera API-nycklar i Key Vault
3. Kontrollera Managed Identity access
4. Starta om backend vid behov
5. Verifiera:

   * AI-chat
   * personas
   * konversationshistorik

### RTO/RPO

* RTO: < 60 minuter
* RPO: 0 minuter

---

# 🔐 Säkerhetsincidenter

## Vid misstänkt kompromettering

### Procedur

1. Isolera påverkad resurs
2. Blockera åtkomst i Entra ID
3. Rotera secrets i Azure Key Vault
4. Analysera loggar i:

   * Azure Monitor
   * Application Insights
   * Entra ID logs
5. Återställ senaste säkra version
6. Dokumentera incident

---

# 🚨 Incidenthantering

## Incidentnivåer

| Nivå  | Beskrivning               |
| ----- | ------------------------- |
| Sev 1 | Total systemnedtid        |
| Sev 2 | Kritisk funktion påverkad |
| Sev 3 | Begränsad påverkan        |
| Sev 4 | Mindre störning           |

---

# 📊 Verifiering efter återställning

## Funktionella kontroller

* Entra ID inloggning
* API-funktionalitet
* databasåtkomst
* AI-chat
* filhantering
* e-postutskick
* kurs- och testflöden

## Tekniska kontroller

* CPU och minne
* API latency
* SQL queries
* Service Bus köer
* loggflöden
* CDN och Front Door

---

# 📋 Kommunikationsplan

## Ansvar vid incident

| Roll              | Ansvar               |
| ----------------- | -------------------- |
| MOV-team          | Incidentkoordinering |
| Java-team         | Återställning        |
| Driftansvarig     | Statuskommunikation  |
| Säkerhetsansvarig | Riskbedömning        |

## Kommunikationskanaler

* Microsoft Teams
* Azure Monitor alerts
* Incidentkanal
* E-post

---

# 🧪 Test av återställning

## Återkommande tester

| Test                 | Frekvens          |
| -------------------- | ----------------- |
| SQL restore test     | Kvartalsvis       |
| Blob restore test    | Kvartalsvis       |
| Service Bus recovery | Kvartalsvis       |
| Deployment rollback  | Vid varje release |
| DR-övning            | 1 gång per år     |

---

# 📈 Skalning & tillgänglighet

* Azure-tjänster hanterar automatisk skalning
* CI/CD möjliggör snabb återställning
* CDN avlastar media och frontend
* köbaserade system (Service Bus) isolerar fel

---

# 🧯 Disaster Recovery (DR)

Vid större incident:

1. Identifiera påverkat system
2. Aktivera restore (PITR / rollback)
3. Starta om beroende tjänster
4. Verifiera systemfunktionalitet
5. Eskalera till MOV-team

---

# 📌 Sammanfattning

Återställningsstrategin bygger på Azure-native recovery, kombinerat med CI/CD-baserad rollback via GitHub Actions.

Systemet är designat för:

* snabb återställning
* minimal dataförlust
* hög tillgänglighet
* robust incidenthantering
* full spårbarhet via loggning och övervakning