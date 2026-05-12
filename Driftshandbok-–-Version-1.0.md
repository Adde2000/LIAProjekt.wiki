# 📘 Driftshandbok – Version 1.0

## 🎯 Syfte

Denna driftshandbok beskriver hur systemet driftas, övervakas och hanteras i produktion. Dokumentet är framtaget för att säkerställa stabil drift, snabb incidenthantering och tydlig ansvarsfördelning mellan MOV-team och utvecklingsteam.

---

# 🧭 Systemöversikt

Systemet är en molnbaserad plattform byggd på Microsoft Azure och består av:

* Frontend i Azure Static Web Apps
* Backend i Azure App Service (Java)
* Databas i Azure SQL Database
* Filer och media i Azure Blob Storage
* Asynkrona flöden via Azure Service Bus + Azure Functions
* AI-funktioner via Azure OpenAI
* Identitet via Microsoft Entra ID
* Säker nyckelhantering via Azure Key Vault
* Global distribution via Azure Front Door (CDN)

---

# 👥 Ansvarsfördelning

| Område                  | Ansvar                |
| ----------------------- | --------------------- |
| Drift och infrastruktur | MOV-team              |
| Incidenthantering       | MOV-team              |
| Databasåterställning    | MOV-team              |
| Övervakning             | MOV-team              |
| Applikationskod         | Java-team             |
| Deployment              | Java-team (via CI/CD) |
| Säkerhet och access     | MOV-team              |

---

# 🚨 Driftövervakning

## 📊 Verktyg

Systemet övervakas via:

* Azure Monitor
* Application Insights
* Entra ID Sign-in logs
* Service Bus metrics
* SQL Performance Insights

---

## 🔔 Larmnivåer

| Nivå    | Beskrivning                        |
| ------- | ---------------------------------- |
| Kritisk | Systemet nere eller allvarligt fel |
| Hög     | Del av funktion påverkas           |
| Medel   | Försämrad prestanda                |
| Låg     | Information / varning              |

---

## 📌 Vanliga larm

* App Service CPU överbelastad
* SQL timeouts
* Service Bus kö växer
* AI API latency ökar
* Failed logins (Entra ID)

---

# 🖥 Drift av komponenter

## 🌐 Frontend (Azure Static Web Apps)

### Drift

* Automatiserad deployment via GitHub Actions
* Global distribution via CDN
* Ingen manuell drift krävs

### Vanliga problem

* Cache-problem i webbläsare
* Felaktig API-konfiguration

---

## ⚙ Backend (Azure App Service)

### Drift

* Kör Java API
* Autoskalning aktiverad
* Patchning hanteras av Azure

### Kontrollpunkter

* API health endpoint
* Loggar i Application Insights
* CPU och minnesanvändning

---

## 🗄 Databas (Azure SQL Database)

### Drift

* Fullt hanterad av Azure
* Automatisk backup och patchning
* Point-in-Time Restore tillgängligt

### Övervakning

* Query performance
* DTU/vCore usage
* Connection errors

---

## 📦 Blob Storage

### Drift

* Lagrar filer och media
* Redundans och versionering aktiverat
* Åtkomst via SAS-token

---

## 📨 Service Bus & Functions

### Drift

* Hanterar köer för e-post och notifieringar
* Azure Functions processar jobb

### Övervakning

* Queue length
* Dead-letter queue
* Function failures

---

## 🤖 Azure OpenAI

### Drift

* AI-anrop via backend
* Rate limiting aktiverat
* Loggning utan känslig data

---

# 🔐 Säkerhet i drift

## Autentisering

* Microsoft Entra ID används för SSO
* MFA krävs för alla användare
* Tokenbaserad åtkomst (OAuth2 / OIDC)

---

## Åtkomstkontroll

* Least privilege (RBAC)
* Conditional Access regler
* Compliant devices krävs via MDM

---

## Hemligheter

* Azure Key Vault används
* Inga credentials lagras i kod
* Managed Identity används mellan tjänster

---

# 🚨 Incidenthantering

## 1. Identifiering

* Larm via Azure Monitor
* Fel i Application Insights
* Användarrapporter

---

## 2. Klassificering

* Sev 1: Total driftstörning
* Sev 2: Kritisk funktion påverkad
* Sev 3: Begränsad påverkan
* Sev 4: Mindre fel

---

## 3. Åtgärd

MOV-team ansvarar för:

* analys av incident
* rollback vid behov
* återställning av tjänster
* databas restore (PITR)
* återstart av tjänster

---

## 4. Kommunikation

* Statusuppdatering via Teams
* Incidentlogg dokumenteras
* MOV informerar berörda team

---

# 🔄 Deployment & release

## CI/CD

* GitHub Actions används
* Automatisk build, test och deploy
* Separata miljöer: dev / test / prod

---

## Rollback

Vid fel:

1. Identifiera senaste stabila version
2. Kör GitHub Actions rollback
3. Verifiera API och frontend
4. Kontrollera loggar

---

# 📊 Backup & återställning

## Databas

* Automatisk backup (Azure SQL)
* Point-in-Time Restore (PITR)

## Filer

* Blob versioning
* Soft delete

## Applikation

* Återställs via Git version + CI/CD

---

# 📈 Prestanda & skalning

* Autoskalning i App Service
* SQL skalar via vCore/DTU
* CDN avlastar media
* Service Bus hanterar köbelastning

---

# 🧪 Kontrollpunkter vid drift

Daglig kontroll:

* API health
* CPU och minne
* SQL prestanda
* Queue status
* Larm i Application Insights

---

# 📋 Dokumentation & loggning

* Alla API-anrop loggas med request-id och user-id
* Application Insights används för spårbarhet
* Audit logs för säkerhetskritiska ändringar

---

# 🧯 Disaster Recovery (DR)

Vid större incident:

1. Identifiera påverkat system
2. Aktivera restore (PITR / rollback)
3. Starta om tjänster
4. Verifiera funktionalitet
5. Eskalera till MOV vid behov

---

# 📌 Sammanfattning

Driftmiljön är helt molnbaserad och bygger på Azure-hanterade tjänster. MOV-teamet ansvarar för drift, övervakning och återställning, medan Java-teamet ansvarar för applikationskod och deployment via CI/CD.

Systemet är designat för:

* hög tillgänglighet
* automatisk skalning
* snabb återställning
* säker åtkomst via Entra ID
* robust loggning och spårbarhet