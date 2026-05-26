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

Här är hela Exchange-guiden i en ren version för kopiering:

---

# Exchange Online – Felsökningsguide

## Syfte

Denna guide beskriver hur problem med e-postutskick via Exchange Online identifieras, analyseras och åtgärdas.

---

# Systemflöde för e-post

1. Backend triggar e-postevent
2. Event skickas till Azure Service Bus
3. Azure Functions processar meddelandet
4. Exchange Online skickar e-post
5. Loggning sker i Application Insights

---

# Vanliga problem

## E-post skickas inte

### Orsaker

* Service Bus kö fastnar
* Azure Functions felar
* fel i Exchange Online autentisering
* fel eller saknad Key Vault secret

### Felsökning

* kontrollera Service Bus queue length
* kontrollera dead-letter queue
* kontrollera Azure Functions logs
* kontrollera Application Insights

---

## Fördröjda utskick

### Orsaker

* hög belastning i kö
* throttling i Exchange Online
* långsam skalning av Azure Functions

### Åtgärder

* öka Function concurrency
* rensa backlog i Service Bus
* kontrollera rate limits i Exchange Online

---

## Fel avsändare

### Orsaker

* fel konfiguration i Exchange Online
* saknade SPF, DKIM eller DMARC inställningar
* fel tenant- eller domäninställning

### Åtgärder

* verifiera DNS-inställningar (SPF, DKIM, DMARC)
* kontrollera avsändarkonto i Exchange Online
* validera tenant-konfiguration

---

## Authentication failure

### Orsaker

* utgången secret i Azure Key Vault
* fel Managed Identity-åtkomst
* fel i App Registration

### Åtgärder

* uppdatera secret i Key Vault
* kontrollera RBAC-behörigheter
* starta om Azure Functions

---

# Övervakning

## Verktyg

* Application Insights
* Azure Monitor
* Service Bus metrics
* Exchange Online loggar

---

# Säkerhet

* SPF, DKIM och DMARC måste vara korrekt konfigurerade
* endast godkända avsändare får användas
* secrets lagras i Azure Key Vault
* Managed Identity används där det är möjligt

---

# Incidenthantering

## Sev 1

* totalt stopp i e-postsystemet
* eskalering till MOV-team

## Sev 2

* fördröjda utskick

## Sev 3

* enstaka fel

---

# Snabbåtgärder

* starta om Azure Functions
* kontrollera Service Bus köer
* verifiera Exchange Online credentials
* kontrollera Key Vault access

---

# Sammanfattning

E-postlösningen är byggd på en asynkron köbaserad arkitektur där fel isoleras från kärnsystemet och kan återställas utan påverkan på övriga systemdelar.