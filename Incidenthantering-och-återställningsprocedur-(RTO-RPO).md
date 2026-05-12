# 📘 Återställningsprocedur (RTO/RPO)

## Syfte

Syftet med återställningsproceduren är att säkerställa att systemet kan återställas snabbt, säkert och kontrollerat vid incidenter såsom:

* systemfel
* dataförlust
* felaktig deployment
* korruption av data
* driftstörningar i Azure-tjänster
* säkerhetsincidenter

Dokumentationen definierar:

* återställningsmål (RTO/RPO)
* ansvarsfördelning
* återställningsprocesser
* prioriteringsordning
* verifiering efter återställning

---

# 📊 Definitioner

## RTO — Recovery Time Objective

Maximal accepterad tid som systemet får vara otillgängligt innan återställning måste vara genomförd.

## RPO — Recovery Point Objective

Maximal accepterad mängd data som får gå förlorad vid incident.

---

# 🎯 RTO/RPO-mål

| Komponent                   | RTO        | RPO      |
| --------------------------- | ---------- | -------- |
| Frontend (Static Web Apps)  | < 30 min   | 0 min    |
| Backend (App Service)       | < 60 min   | 0 min    |
| Azure SQL Database          | < 60 min   | < 5 min  |
| Blob Storage                | < 60 min   | < 15 min |
| Azure Service Bus           | < 30 min   | < 5 min  |
| Azure OpenAI                | < 60 min   | 0 min    |
| CI/CD Pipelines             | < 60 min   | 0 min    |
| Application Insights / Logs | < 4 timmar | < 15 min |

---

# 🧩 Ansvarsfördelning

| Område                           | Ansvar                       |
| -------------------------------- | ---------------------------- |
| Infrastruktur och Azure-tjänster | MOV-team                     |
| Deployment och applikationskod   | Java-team                    |
| Databasåterställning (Azure SQL) | MOV-team                     |
| Incidenthantering                | MOV-team                     |
| Övervakning och larm             | MOV-team                     |
| GitHub Actions rollback          | Java-team                    |
| Säkerhetsincidenter              | MOV-team + säkerhetsansvarig |

---

# 🔄 Återställningsstrategi

## 1. Frontend (Azure Static Web Apps)

### Återställningsmetod

Frontend återställs genom:

* redeployment via GitHub Actions
* rollback till tidigare release/tag
* återpublicering av statiska filer

### Procedur

1. Identifiera senaste stabila release
2. Starta rollback via GitHub Actions
3. Verifiera deployment-status
4. Verifiera:

   * autentisering
   * routing
   * API-kommunikation
   * AI-funktioner
5. Bekräfta tillgänglighet

### RTO/RPO

* RTO: < 30 minuter
* RPO: 0 minuter

---

# 🖥 Azure App Service

## Återställningsmetod

Backend återställs genom:

* redeployment via GitHub Actions
* deployment slots / swap
* rollback till tidigare version

## Procedur

1. Stoppa felaktig deployment
2. Identifiera senaste stabila build
3. Deploya tidigare release
4. Verifiera:

   * API-health checks
   * Entra ID-autentisering
   * SQL-anslutning
   * Service Bus
   * OpenAI-integration
5. Övervaka logs i Application Insights

## RTO/RPO

* RTO: < 60 minuter
* RPO: 0 minuter

---

# 🗄 Azure SQL Database

## Återställningsmetod

Azure SQL Database använder:

* automatiserade backup
* Point-in-Time Restore (PITR)
* geo-redundant backup

## Procedur

1. Identifiera tidpunkt för incident
2. Starta Point-in-Time Restore
3. Återställ databas till ny instans
4. Verifiera dataintegritet
5. Uppdatera anslutningar vid behov
6. Validera:

   * användardata
   * kursdata
   * testresultat
   * AI-konversationer
7. Öppna system för användare

## RTO/RPO

* RTO: < 60 minuter
* RPO: < 5 minuter

---

# 📦 Azure Blob Storage

## Återställningsmetod

Blob Storage använder:

* soft delete
* blob versioning
* geo-redundans (RA-GRS rekommenderas)

## Procedur

1. Identifiera förlorade filer
2. Återställ via:

   * blob versioning
   * soft delete
3. Verifiera:

   * videoåtkomst
   * dokument
   * metadata
4. Verifiera CDN-cache

## RTO/RPO

* RTO: < 60 minuter
* RPO: < 15 minuter

---

# 📨 Azure Service Bus

## Återställningsmetod

Service Bus använder:

* durable queues
* dead-letter queue
* retry policies

## Procedur

1. Identifiera stoppade meddelanden
2. Kontrollera dead-letter queue
3. Reprocessa meddelanden
4. Starta om workers (Azure Functions)
5. Verifiera:

   * e-postutskick
   * notifieringar
   * köbearbetning

## RTO/RPO

* RTO: < 30 minuter
* RPO: < 5 minuter

---

# 🤖 Azure OpenAI

## Återställningsmetod

Vid driftstörning:

* fallback till sekundär deployment/region (framtida stöd)
* återanslutning via backend

## Procedur

1. Identifiera fel i AI-tjänst
2. Kontrollera Azure-status
3. Verifiera API-nycklar och Managed Identity
4. Starta om backend vid behov
5. Verifiera:

   * AI-chat
   * personas
   * konversationshistorik

## RTO/RPO

* RTO: < 60 minuter
* RPO: 0 minuter

---

# 🔐 Säkerhetsincidenter

## Vid misstänkt kompromettering

### Procedur

1. Isolera påverkad tjänst
2. Inaktivera credentials/access
3. Rotera secrets i Key Vault
4. Verifiera loggar i:

   * Application Insights
   * Azure Monitor
   * Entra ID logs
5. Återställ system från verifierad version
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

# 📈 Verifiering efter återställning

## Funktionella kontroller

* Inloggning via Entra ID
* API-respons
* Databasåtkomst
* Kursfunktioner
* Tester
* AI-chat
* Filuppladdning/nedladdning
* E-postutskick

## Tekniska kontroller

* Health endpoints
* CPU/minne
* SQL-anslutningar
* Queue processing
* Loggning fungerar
* Front Door/CDN fungerar

---

# 📋 Kommunikationsplan

## Vid incident

| Roll              | Ansvar                |
| ----------------- | --------------------- |
| MOV-team          | Incidentkoordinering  |
| Java-team         | Teknisk återställning |
| Driftansvarig     | Statusuppdateringar   |
| Säkerhetsansvarig | Säkerhetsbedömning    |

## Kommunikationskanaler

* Teams
* E-post
* Incidentkanal
* Azure Monitor alerts

---

# 🧪 Test av återställning

## Rekommendation

Återställningsprocedurer ska testas regelbundet:

| Test                 | Frekvens      |
| -------------------- | ------------- |
| SQL restore test     | Kvartalsvis   |
| Deployment rollback  | Varje release |
| Blob restore         | Kvartalsvis   |
| Service Bus recovery | Kvartalsvis   |
| DR-övning            | 1 gång per år |

---

# ✅ Sammanfattning

Systemet använder Azure-hanterade återställningsmekanismer tillsammans med CI/CD-baserad redeployment för att säkerställa:

* hög tillgänglighet
* snabb återställning
* minimal dataförlust
* spårbar incidenthantering

Kritiska komponenter såsom Azure SQL Database, Blob Storage och Service Bus använder inbyggda redundans- och återställningsfunktioner, medan frontend och backend återställs via versionshanterade deployments genom GitHub Actions.