# Konfigurationsspecifikation

## 1. Syfte

Syftet med denna konfigurationsspecifikation är att beskriva hur systemets Azure-resurser, applikationer, säkerhetsinställningar och integrationer ska konfigureras för att säkerställa en säker, stabil och reproducerbar driftmiljö.

Systemet använder två separata miljöer: **Development (DEV)** och **Production (PROD)**. Development används för utveckling, verifiering och testning av nya funktioner. Production används för skarp drift. Distribution mellan miljöerna sker via GitHub Actions och följer etablerade releaseprocesser.

---

# 2. Miljöer

## Utvecklingsmiljö (DEV)

| Komponent           | Konfiguration                         |
| ------------------- | ------------------------------------- |
| Frontend            | Azure Static Web Apps (Development)   |
| Backend             | Azure App Service (Development)       |
| Databas             | Azure SQL Database (Development)      |
| Storage             | Azure Blob Storage (Development)      |
| AI                  | Azure OpenAI (Development Deployment) |
| Meddelandeköer      | Azure Service Bus (Development)       |
| Service Bus Worker  | Azure Functions (Development)         |
| CDN                 | Azure Front Door (Development)        |
| Hemlighetshantering | Azure Key Vault (Development)         |
| Loggning            | Application Insights (Development)    |

### Syfte

Används för utveckling, verifiering av nya funktioner och integrationstester innan release till produktion.

---

## Produktionsmiljö (PROD)

| Komponent           | Konfiguration                        |
| ------------------- | ------------------------------------ |
| Frontend            | Azure Static Web Apps (Production)   |
| Backend             | Azure App Service (Production)       |
| Databas             | Azure SQL Database (Production)      |
| Storage             | Azure Blob Storage (Production)      |
| AI                  | Azure OpenAI (Production Deployment) |
| Meddelandeköer      | Azure Service Bus (Production)       |
| Service Bus Worker  | Azure Functions (Production)         |
| CDN                 | Azure Front Door (Production)        |
| Hemlighetshantering | Azure Key Vault (Production)         |
| Loggning            | Application Insights (Production)    |

### Syfte

Används för skarp drift och tillgängliggörande av systemet för slutanvändare.

---

# 3. Microsoft Entra ID

## Syfte

Microsoft Entra ID används för autentisering, identitetshantering och behörighetsstyrning inom systemet. Tjänsten möjliggör säker inloggning, Single Sign-On (SSO) och rollbaserad åtkomstkontroll för användare och applikationer.

## Tenant

```text
CampusMolndal.onmicrosoft.com
```

## App Registrations

### Frontend

| Inställning  | Värde                         |
| ------------ | ----------------------------- |
| Typ          | Single Page Application (SPA) |
| OAuth2       | Aktiverat                     |
| Redirect URI | Frontend-URL                  |
| MFA          | Obligatoriskt                 |

### Backend

| Inställning   | Värde                                     |
| ------------- | ----------------------------------------- |
| Typ           | Web API                                   |
| OAuth2        | Aktiverat                                 |
| Exponerat API | Ja                                        |
| Roller        | Admin, CourseAdmin, Participant, External |

---

# 4. Azure Static Web Apps

## Syfte

Azure Static Web Apps används för hosting av systemets frontend-applikation. Tjänsten tillhandahåller säker och skalbar distribution av statiska webbresurser samt integreras med Microsoft Entra ID för autentisering och behörighetsstyrning.

## Hosting

| Inställning | Värde |
|------------|--------|
| Hostingtyp | Static Web App |
| HTTPS | Aktiverad |
| CDN | Azure Front Door |

## Autentisering

| Inställning | Värde |
|------------|--------|
| Identitetsleverantör | Microsoft Entra ID |
| Single Sign-On | Aktiverad |
| OAuth2/OpenID Connect | Aktiverad |
| Multi-Factor Authentication | Obligatorisk |

## Säkerhet

* HTTPS krävs för all kommunikation
* Åtkomst styrs via Microsoft Entra ID
* Ingen känslig data lagras i klienten
* Säker kommunikation med backend via JWT-token

## Integrationer

* Microsoft Entra ID
* Azure App Service
* Azure Front Door
* Application Insights

## Distribution

Frontend distribueras automatiskt via GitHub Actions vid godkända förändringar i repositoryt.

# 4. Azure App Service

## Syfte

Azure App Service används för hosting och exekvering av systemets backend-applikation. Tjänsten tillhandahåller en hanterad driftmiljö för Java-applikationen med stöd för skalning, övervakning och säker integration med övriga Azure-resurser.

## Runtime

```text
Java 21
```

## Skalning

| Inställning   | Värde     |
| ------------- | --------- |
| Min instanser | 1         |
| Max instanser | 5         |
| Autoskalning  | Aktiverad |

## Säkerhet

* HTTPS Only = Enabled
* TLS Minimum Version = 1.2
* Managed Identity = Enabled

## Applikationsinställningar

| Nyckel          | Källa             |
| --------------- | ----------------- |
| SQL_ENDPOINT    | App Configuration |
| STORAGE_ACCOUNT | App Configuration |
| KEYVAULT_URI    | App Configuration |
| OPENAI_ENDPOINT | App Configuration |

---

# 5. Azure SQL Database

## Syfte

Azure SQL Database används för lagring och hantering av systemets relationsdata. Tjänsten säkerställer hög tillgänglighet, säker datalagring och stöd för transaktionshantering samt backup och återställning.

## Databasnivå

| Inställning                  | Värde     |
| ---------------------------- | --------- |
| Backup                       | Aktiverad |
| Point-in-Time Restore (PITR) | Aktiverad |
| Kryptering                   | Aktiverad |
| Azure AD Authentication      | Aktiverad |

## Åtkomst

| Typ              | Konfiguration |
| ---------------- | ------------- |
| Public Access    | Avstängd      |
| Private Endpoint | Aktiverad     |
| Managed Identity | Aktiverad     |

---

# 6. Azure Blob Storage

## Syfte

Azure Blob Storage används för lagring av kursmaterial, videofiler, dokument och AI-relaterat innehåll. Filer organiseras i separata containers baserat på användningsområde för att säkerställa en strukturerad och skalbar lagringslösning. Innehåll distribueras till klienter via Azure Front Door för att förbättra prestanda, tillgänglighet och säkerhet.

## Säkerhet

| Inställning   | Värde     |
| ------------- | --------- |
| Public Access | Avstängd  |
| HTTPS Only    | Aktiverad |
| Soft Delete   | Aktiverad |
| Versioning    | Aktiverad |

## Containers

| Container       | Syfte                                       |
| --------------- | ------------------------------------------- |
| course-videos   | Kursfilmer och videomaterial                |
| course-material | Kursmaterial, dokument och filer            |
| ai-content      | AI-genererat innehåll och AI-relaterad data |

---

# 7. Azure OpenAI

## Syfte

Azure OpenAI används för att tillhandahålla AI-baserade funktioner såsom chatt, innehållsgenerering och kontextuell informationshantering. Tjänsten integreras med systemets backend och använder Microsofts säkra Azure-infrastruktur.

## Modellkonfiguration

| Modell           | Syfte               |
| ---------------- | ------------------- |
| GPT-4o           | AI-chat             |
| Embedding-modell | Sökning och kontext |

## Säkerhet

* Private Endpoint aktiverad
* Managed Identity används
* Rate limiting aktiverat

## Loggning

* Request-id loggas
* User-id loggas
* Promptar lagras inte permanent
* Ingen känslig användardata loggas

---

### Syfte

Används för skarp drift och tillgängliggörande av systemet för slutanvändare.

---

# 8. Azure Service Bus

## Syfte

Azure Service Bus används för att hantera asynkrona meddelandeflöden mellan systemets komponenter. Genom köbaserad kommunikation avlastas backend-applikationen samtidigt som robusthet och skalbarhet säkerställs.

## Namespace

En separat Service Bus Namespace används per miljö för att separera utvecklings- och produktionsdata.

## Köer

| Kö                  | Syfte                                |
| ------------------- | ------------------------------------ |
| email-queue         | E-postutskick                        |
| notification-queue  | Notifieringar                        |
| ai-processing-queue | Framtida AI-relaterade bakgrundsjobb |

## Säkerhet

* Managed Identity används för autentisering
* Public Access begränsas enligt Azure-rekommendationer
* TLS 1.2 eller högre krävs
* Least Privilege-principen tillämpas för köåtkomst

## Dead Letter Queue

Aktiverad för samtliga köer.

## Retry

| Inställning | Värde        |
| ----------- | ------------ |
| Max retries | 5            |
| Backoff     | Exponentiell |

## Integrationer

* Azure App Service
* Service Bus Worker (Azure Functions)
* Exchange Online
* Application Insights

---

# 9. Service Bus Worker (Azure Functions)

## Syfte

Azure Functions används som Service Bus Worker för att asynkront processera meddelanden från Azure Service Bus. Lösningen avlastar backend-applikationen och säkerställer att bakgrundsjobb kan utföras utan att påverka användarupplevelsen.

## Triggers

| Trigger             | Syfte                  |
| ------------------- | ---------------------- |
| Service Bus Trigger | E-postutskick          |
| Service Bus Trigger | Notifieringar          |
| Service Bus Trigger | Framtida bakgrundsjobb |

## Skalning

| Inställning         | Värde               |
| ------------------- | ------------------- |
| Skalning            | Automatisk          |
| Plan                | Consumption Plan    |
| Belastningsstyrning | Service Bus-baserad |

## Säkerhet

* Managed Identity används för autentisering
* Åtkomst till Key Vault sker via RBAC
* TLS 1.2 eller högre används för all kommunikation
* Least Privilege-principen tillämpas

## Integrationer

* Azure Service Bus
* Exchange Online
* Azure Key Vault
* Application Insights

## Loggning

Följande information loggas:

* Processerade meddelanden
* Fel och undantag
* Retry-försök
* Dead Letter-händelser
* Request-id för spårbarhet

---

# 10. Azure Front Door

## Syfte

Azure Front Door används som CDN-lager för global distribution av videofiler, dokument och andra statiska resurser lagrade i Azure Blob Storage. Lösningen säkerställer låg latens, hög tillgänglighet och effektiv leverans av innehåll till användare oavsett geografisk placering.

## Ursprung (Origins)

| Ursprung           | Typ             |
| ------------------ | --------------- |
| Azure Blob Storage | Media och filer |

## Caching

| Inställning  | Värde     |
| ------------ | --------- |
| Edge Caching | Aktiverad |
| HTTPS Only   | Aktiverad |
| Compression  | Aktiverad |

## Säkerhet

* TLS 1.2 eller högre
* Endast HTTPS tillåts
* SAS-token används för skyddad åtkomst till filer
* Blob Storage exponeras inte direkt mot klienter

## Övervakning

Följande information övervakas:

* Trafikmängd
* Cache Hit Ratio
* Bandbreddsanvändning
* Svarstider
* Felstatistik

## Integrationer

* Azure Blob Storage
* Azure Static Web Apps
* Azure App Service
* Azure Monitor
* Application Insights

## Prestanda

* Global edge-caching används för att minska latens
* Avlastar Blob Storage från upprepade nedladdningar
* Optimerad leverans av video, PDF-dokument och kursmaterial
* Skalning sker automatiskt baserat på trafikmängd

---

# Azure Key Vault

## Syfte

Azure Key Vault används för säker lagring och hantering av systemets hemligheter, nycklar och certifikat. Tjänsten möjliggör centraliserad hantering av känslig information utan att exponera den i applikationskod, konfigurationsfiler eller CI/CD-pipelines.

## Hemligheter

| Secret | Användning |
|----------|-------------|
| ExchangeOnline | E-postintegration |
| OpenAI | Azure OpenAI |
| SQL | Databasanslutning |

## Säkerhet

* Private Endpoint aktiverad
* RBAC används för behörighetsstyrning
* Managed Identity används för åtkomst
* Ingen lagring av hemligheter i kod eller konfigurationsfiler
* TLS 1.2 eller högre krävs för all kommunikation

## Åtkomst

Följande resurser har åtkomst till Azure Key Vault via Managed Identity:

* Azure App Service
* Service Bus Worker (Azure Functions)
* Azure OpenAI-integrationer
* GitHub Actions vid behov av deploymentrelaterade hemligheter

## Integrationer

* Azure App Service
* Azure Functions
* Azure OpenAI
* Microsoft Entra ID
* GitHub Actions

## Övervakning

Följande händelser loggas och övervakas:

* Hämtning av hemligheter
* Misslyckade åtkomstförsök
* Behörighetsförändringar
* Nyckel- och certifikathantering

# 10. Loggning och övervakning

## Application Insights

## Syfte

Application Insights används för insamling av telemetri, loggning och prestandaövervakning. Tjänsten möjliggör felsökning, analys av användarbeteenden och övervakning av systemets hälsa i realtid.

Loggning av:

* API-anrop
* Svarstider
* Fel och undantag
* AI-anrop
* Databasanrop
* Service Bus-meddelanden
* Autentiseringshändelser

## Azure Monitor

## Syfte

Azure Monitor används för centraliserad övervakning av systemets resurser, prestanda och tillgänglighet. Tjänsten samlar in mätvärden, loggar och larm för att stödja proaktiv drift och incidenthantering.

* Övervakning av CPU, minne och nätverk
* Dashboards för driftstatus
* Incidentlarm och notifieringar
* Övervakning av App Service, SQL Database, Service Bus och Blob Storage

---

# 11. GitHub Actions

## Syfte

GitHub Actions används för automatisering av bygg-, test- och distributionsprocesser. Tjänsten säkerställer en konsekvent och reproducerbar CI/CD-process för systemets olika miljöer.

## Branchstrategi

| Branch  | Miljö |
| ------- | ----- |
| develop | DEV   |
| main    | PROD  |

## Pipeline

1. Build
2. Unit Tests
3. Integration Tests
4. Security Scan
5. Deployment till DEV
6. Deployment till PROD efter godkänd release

## Säkerhet

* GitHub Secrets används endast för CI/CD-relaterade värden
* Azure-autentisering sker via federerad identitet eller säkra credentials
* Hemligheter hämtas från Azure Key Vault

---

# 12. Namnstandard

## Resource Groups

```text
rg-campus-dev
rg-campus-prod
```

## App Service

```text
app-campus-dev
app-campus-prod
```

## SQL Database

```text
sql-campus-dev
sql-campus-prod
```

## Storage Account

```text
stcampusdev
stcampusprod
```

## Key Vault

```text
kv-campus-dev
kv-campus-prod
```

## Application Insights

```text
appi-campus-dev
appi-campus-prod
```

---

# 13. Nätverkskonfiguration

## Azure Virtual Network

Systemets interna resurser placeras i ett Azure Virtual Network (VNet) för att säkerställa nätverksisolering.

### Anslutna resurser

* Azure SQL Database
* Azure Blob Storage
* Azure OpenAI
* Azure Key Vault

### Säkerhetsprinciper

* Trafik mellan tjänster sker via Private Endpoints
* Ingen direkt publik åtkomst till databaser eller lagring
* Least Privilege-principen tillämpas för samtliga resurser

---

# 14. Managed Identity

## Konfiguration

Managed Identity aktiveras för Azure App Service och används för autentisering mot:

* Azure SQL Database
* Azure Blob Storage
* Azure Service Bus
* Azure Key Vault
* Azure OpenAI

## Säkerhetskrav

* Inga hårdkodade användarnamn eller lösenord
* Automatisk credential-rotation
* Åtkomst styrs via Entra ID och RBAC

---

# 15. Säkerhetskonfiguration

## Autentisering

* OAuth2/OpenID Connect
* Microsoft Entra ID
* Single Sign-On (SSO)
* Multi-Factor Authentication (MFA)

## Auktorisering

Rollbaserad åtkomstkontroll (RBAC):

* Admin
* CourseAdmin
* Participant
* External

## Kommunikationssäkerhet

* HTTPS krävs för all kommunikation
* TLS 1.2 eller högre
* Token-baserad autentisering för API-anrop

## Skydd mot attacker

* Rate limiting
* Throttling
* Inputvalidering
* Skydd mot injektionsattacker
* Azure DDoS Protection

---

# 16. Backup och återställning

## Azure SQL Database

* Automatisk backup
* Point-in-Time Restore (PITR)
* Återställning inom definierad retention-period

## Azure Blob Storage

* Versioning aktiverad
* Soft Delete aktiverad
* Redundans enligt vald Azure-konfiguration

## Applikation

Applikationen återställs genom:

* GitHub Actions deployment pipeline
* Tidigare release-taggar
* Tidigare godkända commits

---

# 17. Konfigurationshantering

## Principer

* Konfiguration separeras från applikationskod
* Miljöspecifika inställningar hanteras centralt
* Hemligheter lagras aldrig i repository

## Källor för konfiguration

| Typ                        | Källa                           |
| -------------------------- | ------------------------------- |
| Hemligheter                | Azure Key Vault                 |
| Infrastrukturinställningar | Azure Portal                    |
| Deploymentinställningar    | GitHub Actions                  |
| Applikationsinställningar  | Azure App Service Configuration |

---

# 18. Sammanfattning

Systemet är konfigurerat enligt Microsoft Azures rekommenderade säkerhets- och driftprinciper med fokus på hög tillgänglighet, säker identitetshantering, skalbarhet och spårbarhet.

Lösningen använder två separata miljöer (DEV och PROD) där frontend hostas i Azure Static Web Apps och backend i Azure App Service. Säker autentisering sker via Microsoft Entra ID med MFA och OAuth2/OpenID Connect. Kommunikation mellan tjänster skyddas genom Managed Identity, Private Endpoints, TLS-kryptering och rollbaserad åtkomstkontroll.

Applikationen integrerar Azure SQL Database, Azure Blob Storage, Azure Service Bus, Azure OpenAI och Exchange Online. Loggning och övervakning sker centralt via Azure Monitor och Application Insights, medan GitHub Actions används för automatiserad bygg-, test- och deploymentsprocess.

Konfigurationen säkerställer att systemet kan drivas, övervakas och vidareutvecklas på ett säkert, skalbart och reproducerbart sätt.t.