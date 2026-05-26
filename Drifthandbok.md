# 📘 Driftshandbok

## 🎯 Syfte

Denna driftshandbok beskriver hur systemet driftas, övervakas och hanteras i produktion. Dokumentet är framtaget för att säkerställa stabil drift, snabb incidenthantering och tydlig ansvarsfördelning mellan MOV-team och utvecklingsteam.

---

# 🧭 Systemöversikt

Systemet är en molnbaserad plattform byggd på Azure och består av följande komponenter:

* Frontend i Azure Static Web Apps
* Backend i Azure App Service
* Databas i Azure SQL Database
* Filer och media i Azure Blob Storage
* Asynkrona flöden via Azure Service Bus och Azure Functions
* AI-funktioner via Azure OpenAI
* Identitetshantering via Microsoft Entra ID
* Hemligheter och nycklar via Azure Key Vault
* Global distribution via Azure Front Door (CDN)
* Övervakning via Azure Monitor och Application Insights

---

# 👥 Ansvarsfördelning

| Område                  | Ansvar    |
| ----------------------- | --------- |
| Drift och infrastruktur | MOV-team  |
| Incidenthantering       | MOV-team  |
| Övervakning             | MOV-team  |
| Säkerhet och access     | MOV-team  |
| Databasåterställning    | MOV-team  |
| Applikationskod         | Java-team |
| Deployment (CI/CD)      | Java-team |

---

# 🚨 Driftövervakning

## 📊 Övervakningsverktyg

Systemet övervakas kontinuerligt via:

* Azure Monitor
* Application Insights
* Entra ID Sign-in logs
* Service Bus metrics
* Azure SQL Insights

---

## 🔔 Larmnivåer

| Nivå    | Beskrivning                                |
| ------- | ------------------------------------------ |
| Kritisk | Systemet är nere eller allvarligt påverkat |
| Hög     | Kritisk funktion är påverkad               |
| Medel   | Försämrad prestanda                        |
| Låg     | Information eller varning                  |

---

## 📌 Vanliga larm

* Hög CPU-belastning i App Service
* SQL timeouts eller långsamma queries
* Växande kö i Service Bus
* Förhöjd latency i Azure OpenAI
* Misslyckade inloggningar i Entra ID

---

# 🖥 Drift av komponenter

## 🌐 Frontend (Azure Static Web Apps)

### Drift

* Automatiserad deployment via GitHub Actions
* Global distribution via Azure Front Door (CDN)
* Ingen manuell drift krävs

### Vanliga problem

* Webbläsarcache
* Felaktiga API-URL:er

---

## ⚙ Backend (Azure App Service)

### Drift

* Kör Java-baserat REST API
* Autoskalning aktiverad
* Managed Identity används
* Patchning hanteras automatiskt av Azure

### Övervakning

* Loggning via Application Insights
* CPU- och minnesanvändning
* API Health endpoints

---

## 🗄 Databas (Azure SQL Database)

### Drift

* Fullt hanterad PaaS-tjänst av Azure
* Automatisk backup och patchning
* Point-in-Time Restore (PITR)

### Övervakning

* Query performance
* DTU/vCore usage

---

## 📦 Blob Storage

### Drift

* Lagrar filer och media
* Versionering och soft delete aktiverat
* Åtkomst via SAS-token
* Levereras via CDN

---

## 📨 Service Bus & Functions

### Drift

* Köbaserad kommunikation för e-post och notifieringar
* Azure Functions bearbetar köjobb asynkront

### Övervakning

* Queue length
* Dead-letter queue
* Function failures

---

## 🤖 Azure OpenAI

### Drift

* AI-anrop sker via backend
* Stateful AI används (konversationshistorik hanteras externt)
* Konversationshistorik lagras i systemet
* Rate limiting implementerat

### Övervakning

* Latency per request
* Token usage

---

# 🔐 Säkerhet i drift

## Autentisering

* Microsoft Entra ID används för SSO
* MFA är obligatoriskt
* OAuth2 / OpenID Connect används för tokenbaserad åtkomst

---

## Auktorisering

* Role-Based Access Control (RBAC):

  * Admin
  * CourseAdmin
  * Participant
  * External
* Least privilege-principen tillämpas
* Conditional Access används

---

## Hemligheter

* Azure Key Vault används för alla secrets
* Ingen känslig data lagras i kod
* Managed Identity används mellan tjänster

---

# 🚨 Incidenthantering

## 1. Identifiering

* Azure Monitor larm
* Application Insights felspårning
* Användarrapporter

---

## 2. Klassificering

| Nivå  | Beskrivning               |
| ----- | ------------------------- |
| Sev 1 | Total driftstörning       |
| Sev 2 | Kritisk funktion påverkad |
| Sev 3 | Begränsad påverkan        |
| Sev 4 | Mindre fel                |

---

## 3. Åtgärd

MOV-team ansvarar för:

* analys av incident
* rollback via CI/CD
* restart/återställning av tjänster
* databasåterställning (PITR)
* felsökning via loggar

---

## 4. Kommunikation

* Statusuppdatering via Teams
* Incidentlogg dokumenteras
* MOV ansvarar för intern kommunikation

---

# 🔄 Deployment & release

## CI/CD

* GitHub Actions används
* Automatisk build, test och deployment
* Separata miljöer: development och produktion

---

## Rollback

Vid fel:

1. Identifiera senaste stabila version
2. Kör rollback via GitHub Actions
3. Verifiera API och frontend
4. Kontrollera loggar i Application Insights

---

# 📊 Backup & återställning

## Databas

* Azure SQL automatiska backups
* Point-in-Time Restore (PITR)

## Filer

* Blob Storage versioning
* Soft delete aktiverat

## Applikation

* Återställning via CI/CD (tidigare commit/tag)

---

# 📈 Prestanda & skalning

* Horisontell autoskalning i Azure App Service
* SQL skalar via vCore/DTU automatiskt
* CDN avlastar media och statiskt innehåll
* Service Bus hanterar köbelastning

---

# 🧪 Kontrollpunkter vid drift

Daglig övervakning:

* API health status
* CPU och minnesanvändning
* SQL prestanda
* Service Bus köstatus
* Application Insights larm

---

# 📋 Loggning & spårbarhet

* Alla API-anrop loggas med request-id och user-id
* Application Insights används för tracing
* Audit logs för säkerhetskritiska händelser
* Distribuerad spårbarhet via Azure Monitor

---

# 🧯 Disaster Recovery (DR)

Vid större incident:

1. Identifiera påverkat system
2. Återställ via PITR eller rollback
3. Starta om tjänster
4. Verifiera funktionalitet
5. Eskalera till MOV-team

---

# 📌 Sammanfattning

Systemet är en fullt molnbaserad lösning där Azure hanterar:

* drift
* skalning
* säkerhet
* backup
* övervakning

MOV-team ansvarar för drift, övervakning, incidenter och återställning, medan Java-team ansvarar för applikationskod och deployment via CI/CD.

Systemet är designat för:

* hög tillgänglighet
* automatisk skalning
* snabb återställning
* säker åtkomst och identitetshantering via Entra ID
* central loggning och spårbarhet via Azure Monitor och Application Insights

---

Här är samma guide i ren kopieringsversion:

---

# Exchange Online – Felsökningsguide

## Syfte

Denna guide beskriver felsökning och åtgärder för e-postflöden via Exchange Online i en asynkron, köbaserad arkitektur.

E-post används för notifieringar såsom registrering, kursavslut och testresultat och hanteras via backend och Azure Service Bus.

---

# Systemflöde för e-post

1. Java-backend i Azure App Service triggar e-postevent
2. Event skickas till Azure Service Bus kö
3. Azure Functions (worker) konsumerar meddelandet
4. Azure Functions hämtar nödvändiga secrets från Azure Key Vault via Managed Identity
5. Azure Functions skickar e-post via Exchange Online (Microsoft 365)
6. Loggning sker i Azure Monitor och Application Insights

---

# Vanliga problem

## E-post skickas inte

### Orsaker

* Azure Service Bus-meddelanden fastnar i kö
* Azure Functions trigger fungerar inte eller har fel
* Fel i Exchange Online-konfiguration eller behörigheter
* Saknade eller utgångna secrets i Azure Key Vault
* Fel i Managed Identity-åtkomst till resurser

### Felsökning

* Kontrollera Service Bus queue length
* Kontrollera dead-letter queue (DLQ)
* Kontrollera Azure Functions execution logs i Application Insights
* Verifiera Key Vault-access via Managed Identity
* Kontrollera att Exchange Online-autentisering fungerar (tenant/app-konfiguration)

---

## Fördröjda e-postutskick

### Orsaker

* Hög belastning i Service Bus kö
* Azure Functions skalar inte tillräckligt snabbt
* Throttling i Exchange Online (Microsoft 365 rate limits)

### Felsökning och åtgärder

* Övervaka Service Bus backlog
* Skala upp Azure Functions concurrency
* Kontrollera throttling-indikatorer i Exchange Online
* Optimera batch-storlek för meddelanden

---

## Fel avsändare eller leveransproblem

### Orsaker

* Fel konfiguration av avsändarkonto i Exchange Online
* Saknade eller felaktiga SPF, DKIM eller DMARC DNS-poster
* Fel tenant-konfiguration i Microsoft 365
* Felaktig From-address i backend-logik

### Felsökning

* Verifiera DNS-konfiguration (SPF, DKIM, DMARC)
* Kontrollera Exchange Online mailbox/avsändarkonto
* Kontrollera backend-konfiguration i App Service
* Validera att rätt avsändaridentitet används i API-anrop

---

## Authentication failure

### Orsaker

* Utgångna eller felaktiga secrets i Azure Key Vault
* Saknad Managed Identity-åtkomst till Key Vault eller Exchange Online
* Fel i appregistrering eller behörigheter i Entra ID
* Felaktig tokenhantering i backend eller Functions

### Felsökning

* Kontrollera Key Vault secret version och giltighet
* Kontrollera RBAC/Access Policies för Managed Identity
* Verifiera App Registration i Entra ID
* Kontrollera Application Insights loggar för autentiseringsfel

---

# Övervakning

## Verktyg

* Azure Monitor (metrics och alerts)
* Application Insights (traces och logs)
* Azure Service Bus metrics
* Azure Functions monitoring
* Exchange Online message trace (Microsoft 365 admin center)

---

# Säkerhet

* SPF, DKIM och DMARC måste vara korrekt konfigurerade för domänen
* All åtkomst till Exchange Online sker via kontrollerad identitet
* Secrets lagras i Azure Key Vault
* Managed Identity används för all intern Azure-kommunikation
* Ingen hårdkodning av credentials i Java-backend eller Functions

---

# Incidenthantering

## Sev 1

* Totalt stopp i e-postflöde
* Eskalering till MOV-team
* Kontroll av Service Bus + Functions + Exchange Online

## Sev 2

* Fördröjda eller intermittenta utskick
* Analys av köbelastning och throttling

## Sev 3

* Enstaka fel eller leveransproblem

---

# Snabbåtgärder

* Starta om Azure Functions worker
* Kontrollera Service Bus backlog och DLQ
* Verifiera Key Vault access och secrets
* Kontrollera Exchange Online message trace
* Granska Application Insights logs

---

# Sammanfattning

E-postlösningen är byggd på en asynkron och skalbar arkitektur där Azure Service Bus avkopplar backend från leverans, och Azure Functions ansvarar för bearbetning och utskick via Exchange Online.

Systemet är designat för hög tillgänglighet, säker nyckelhantering via Azure Key Vault, samt full spårbarhet via Azure Monitor och Application Insights.