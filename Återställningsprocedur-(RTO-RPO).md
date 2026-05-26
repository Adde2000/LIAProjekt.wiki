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
* återställningsprioritet (kritikalitet)
* ansvarsfördelning
* återställningsstrategier per komponent
* fallback-beteende under incident
* verifiering efter återställning
* test av återställningsförmåga

---

# 🧭 Systemöversikt

Återställningsarkitekturen bygger på Azure-hanterade tjänster och CI/CD-baserad deployment:

* Azure Static Web Apps (frontend rollback via GitHub Actions)
* Azure App Service (backend rollback och deployment slots)
* Azure SQL Database (Point-in-Time Restore)
* Azure Blob Storage (versioning och soft delete)
* Azure Service Bus (dead-letter replay och retry)
* Azure Functions (worker recovery)
* Azure OpenAI (stateless API med stateful hantering i backend)
* Azure Key Vault (secret rotation vid incident)
* Azure Monitor och Application Insights (övervakning och loggning)
* GitHub Actions (CI/CD och rollback)

---

# 🧭 Återställningsprioritet (Kritikalitet)

Vid incident återställs systemet i följande ordning:

## 🥇 Tier 1 – Kritiska funktioner (måste fungera först)

* Entra ID autentisering
* Backend (Azure App Service API)
* Azure SQL Database

## 🥈 Tier 2 – Affärsfunktioner

* Azure Service Bus
* Azure Functions
* Azure OpenAI (stateful AI via backend)

## 🥉 Tier 3 – Presentation & media

* Azure Static Web Apps (frontend)
* Azure Blob Storage (media och filer)
* Azure Front Door (CDN cache)

## 📊 Tier 4 – Observability

* Azure Monitor
* Application Insights
* loggning och dashboards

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

| Komponent                  | RTO        | RPO         |
| -------------------------- | ---------- | ----------- |
| Frontend (Static Web Apps) | < 30 min   | 0 min       |
| Backend (App Service)      | < 60 min   | 0 min       |
| Azure SQL Database         | < 60 min   | < 5 min     |
| Azure Blob Storage         | < 60 min   | < 15 min    |
| Azure Service Bus          | < 30 min   | < 5 min     |
| Azure OpenAI               | < 60 min   | 0 min       |
| CI/CD (GitHub Actions)     | < 60 min   | 0 min       |
| Application Insights       | < 4 timmar | Best effort |

---

# 🔄 Fallback-beteende under incident

## Systembeteende vid fel

* Backend kan köras i degraderat läge utan AI-funktioner
* AI (Azure OpenAI) kan stängas av utan att core-system påverkas
* Köer i Service Bus buffrar händelser tills systemet är återställt
* Frontend kan köras utan vissa icke-kritiska funktioner

---

# 🔄 Återställningsstrategi

## 🌐 Frontend (Azure Static Web Apps)

### Återställningsmetod

* GitHub Actions rollback
* redeployment av senaste stabila release
* CDN cache invalidation via Azure Front Door

### Procedur

1. Identifiera senaste stabil version
2. Kör rollback via GitHub Actions
3. Verifiera deployment
4. Kontrollera:

   * Entra ID login
   * API-anslutning
   * routing och SPA
   * AI-integration
5. Bekräfta funktion

### RTO/RPO

* RTO: < 30 min
* RPO: 0 min

---

## 🖥 Backend (Azure App Service)

### Återställningsmetod

* deployment slots (swap till stabil version)
* GitHub Actions rollback
* restart av App Service

### Procedur

1. Stoppa felaktig version
2. Aktivera senaste stabil slot
3. Verifiera:

   * API health
   * Entra ID auth
   * SQL-anslutning
   * Service Bus
   * OpenAI integration
4. Övervaka logs i Application Insights

### RTO/RPO

* RTO: < 60 min
* RPO: 0 min

---

## 🗄 Azure SQL Database

### Återställningsmetod

* Point-in-Time Restore (PITR)
* geo-redundant backup

### Procedur

1. Identifiera tidpunkt för fel
2. Starta restore
3. Skapa ny databasinstans
4. Uppdatera connection strings
5. Verifiera:

   * användare
   * kurser
   * testdata
   * AI-historik

### RTO/RPO

* RTO: < 60 min
* RPO: < 5 min

---

## 📦 Azure Blob Storage

### Återställningsmetod

* versioning
* soft delete
* geo-redundans

### Procedur

1. Identifiera saknade filer
2. Återställ version eller delete-state
3. Verifiera media och metadata
4. Kontrollera CDN-cache

### RTO/RPO

* RTO: < 60 min
* RPO: < 15 min

---

## 📨 Azure Service Bus

### Återställningsmetod

* retry policies
* dead-letter queue replay

### Procedur

1. Kontrollera köstatus
2. Processa dead-letter messages
3. Restart Azure Functions
4. Verifiera e-post och notifieringar

### RTO/RPO

* RTO: < 30 min
* RPO: < 5 min

---

## 🤖 Azure OpenAI (Stateful AI)

### Återställningsmodell

* Azure OpenAI är stateless
* konversationshistorik lagras i backend (SQL/Storage)
* state återställs automatiskt vid backend-restore

### Procedur

1. Kontrollera OpenAI availability
2. Verifiera Key Vault secrets
3. Kontrollera backend state-store
4. Återstarta API vid behov
5. Verifiera:

   * chatthistorik
   * personas
   * kontextbaserade svar

### RTO/RPO

* RTO: < 60 min
* RPO: 0 min

---

# 🔐 Säkerhetsincidenter

## Vid misstänkt kompromettering

1. Isolera resurs
2. Blockera åtkomst i Entra ID
3. Rotera secrets i Key Vault
4. Analysera logs (Monitor + App Insights + Entra logs)
5. Återställ senaste säkra version
6. Dokumentera incident

---

# 🚨 Incidenthantering

## Klassificering

| Nivå  | Beskrivning        |
| ----- | ------------------ |
| Sev 1 | Total systemnedtid |
| Sev 2 | Kritisk påverkan   |
| Sev 3 | Begränsad påverkan |
| Sev 4 | Mindre fel         |

---

# 📊 Verifiering efter återställning

## Funktionella kontroller

* Entra ID login
* API funktionalitet
* SQL data
* AI chat
* filhantering
* e-postflöden
* kurs- och testflöden

## Tekniska kontroller

* CPU och minne
* latency
* SQL queries
* Service Bus köer
* logs
* CDN status

---

# 📋 Kommunikationsplan

| Roll              | Ansvar            |
| ----------------- | ----------------- |
| MOV-team          | koordinering      |
| Java-team         | återställning     |
| Driftansvarig     | statusuppdatering |
| Säkerhetsansvarig | riskanalys        |

---

## Kommunikationskanaler

* Teams
* Azure Monitor alerts
* Incidentkanal
* E-post

---

# 🧪 Test av återställning

| Test                 | Frekvens    |
| -------------------- | ----------- |
| SQL restore test     | Kvartalsvis |
| Blob restore test    | Kvartalsvis |
| Service Bus recovery | Kvartalsvis |
| Rollback test        | Vid release |
| DR-övning            | Årligen     |

---

# 📈 Skalning & tillgänglighet

* autoskalning i App Service
* SQL elastic scaling
* CDN avlastning
* köbaserad isolering via Service Bus

---

# 🧯 Disaster Recovery

Vid större incident:

1. Identifiera påverkat system
2. Starta restore (PITR/rollback)
3. Starta beroenden i Tier-ordning
4. Verifiera funktionalitet
5. Eskalera till MOV-team

---

# 📌 Sammanfattning

Systemet är designat för:

* snabb återställning
* minimal dataförlust
* tydlig återställningsprioritet
* robust CI/CD-baserad recovery
* full spårbarhet via Azure Monitor

---