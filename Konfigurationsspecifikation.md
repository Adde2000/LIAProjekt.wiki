# Konfigurationsspecifikation

## 1. Syfte

Syftet med denna konfigurationsspecifikation är att beskriva hur systemets Azure-resurser, applikationer, säkerhetsinställningar och integrationer ska konfigureras för att säkerställa en säker, stabil och reproducerbar driftmiljö.

Systemet använder två separata miljöer: **Development (DEV)** och **Production (PROD)**. Development används för utveckling, verifiering och testning av nya funktioner. Production används för skarp drift. Distribution mellan miljöerna sker via GitHub Actions och följer etablerade releaseprocesser.

---

# 2. Miljöer

## Utvecklingsmiljö (DEV)

| Komponent | Konfiguration                         |
| --------- | ------------------------------------- |
| Frontend  | Azure Static Web Apps (Development)   |
| Backend   | Azure App Service (Development)       |
| Databas   | Azure SQL Database (Development)      |
| Storage   | Azure Blob Storage (Development)      |
| AI        | Azure OpenAI (Development Deployment) |
| Loggning  | Application Insights (Development)    |

### Syfte

Används för utveckling, verifiering av nya funktioner och integrationstester innan release till produktion.

---

## Produktionsmiljö (PROD)

| Komponent | Konfiguration                        |
| --------- | ------------------------------------ |
| Frontend  | Azure Static Web Apps (Production)   |
| Backend   | Azure App Service (Production)       |
| Databas   | Azure SQL Database (Production)      |
| Storage   | Azure Blob Storage (Production)      |
| AI        | Azure OpenAI (Production Deployment) |
| Loggning  | Application Insights (Production)    |

### Syfte

Används för skarp drift och tillgängliggörande av systemet för slutanvändare.

---

# 3. Microsoft Entra ID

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

# 4. Azure App Service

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

## Säkerhet

| Inställning   | Värde    |
| ------------- | -------- |
| Public Access | Disabled |
| HTTPS Only    | Enabled  |
| Soft Delete   | Enabled  |
| Versioning    | Enabled  |

## Containers

| Container  | Syfte                 |
| ---------- | --------------------- |
| videos     | Kursfilmer            |
| documents  | Kursmaterial          |
| ai-content | AI-genererat innehåll |

---

# 7. Azure OpenAI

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

# 8. Azure Service Bus

## Köer

| Kö                 | Syfte         |
| ------------------ | ------------- |
| email-queue        | E-postutskick |
| notification-queue | Notifieringar |

## Dead Letter Queue

Aktiverad för samtliga köer.

## Retry

| Inställning | Värde        |
| ----------- | ------------ |
| Max retries | 5            |
| Backoff     | Exponentiell |

---

# 9. Azure Key Vault

## Hemligheter

| Secret         | Användning |
| -------------- | ---------- |
| ExchangeOnline | E-post     |
| OpenAI         | AI         |
| SQL            | Databas    |

## Säkerhet

* Private Endpoint aktiverad
* RBAC används för behörighetsstyrning
* Managed Identity används för åtkomst
* Ingen lagring av hemligheter i kod eller konfigurationsfiler

---

# 10. Loggning och övervakning

## Application Insights

Loggning av:

* API-anrop
* Svarstider
* Fel och undantag
* AI-anrop
* Databasanrop
* Service Bus-meddelanden
* Autentiseringshändelser

## Obligatoriska loggfält

```json
{
  "requestId": "...",
  "userId": "...",
  "timestamp": "...",
  "endpoint": "...",
  "statusCode": 200
}
```

## Azure Monitor

* Övervakning av CPU, minne och nätverk
* Dashboards för driftstatus
* Incidentlarm och notifieringar
* Övervakning av App Service, SQL Database, Service Bus och Blob Storage

---

# 11. GitHub Actions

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

Konfigurationen säkerställer att systemet kan drivas, övervakas och vidareutvecklas på ett säkert, skalbart och reproducerbart sätt.