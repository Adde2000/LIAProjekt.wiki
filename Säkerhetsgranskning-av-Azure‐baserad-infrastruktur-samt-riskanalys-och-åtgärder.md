# 🔐 Säkerhetsgranskning av infrastruktur

## 1. Syfte

Syftet med denna säkerhetsgranskning är att identifiera, analysera och bedöma säkerheten i den övergripande molninfrastrukturen. Fokus ligger på autentisering, nätverkssäkerhet, dataskydd, åtkomstkontroll, loggning samt skydd mot externa och interna hot.

---

# 2. Översikt av arkitektur

Systemet består av:

* Frontend i Azure Static Web Apps
* Backend i Azure App Service
* Databas i Azure SQL Database
* Filsystem i Azure Blob Storage
* Asynkrona flöden via Azure Service Bus och Azure Functions
* AI via Azure OpenAI
* Identitet via Microsoft Entra ID
* Hemligheter i Azure Key Vault
* Nätverkssäkerhet via Virtual Network och Private Endpoints
* Övervakning via Azure Monitor och Application Insights

---

# 3. Identitet och åtkomstkontroll

## 3.1 Autentisering

* SSO hanteras via Microsoft Entra ID
* OAuth2 / OpenID Connect används för autentisering
* MFA är obligatoriskt för alla användare

## Bedömning:

Starkt skydd mot obehörig åtkomst genom central identitetshantering och MFA.

---

## 3.2 Auktorisering

* Rollbaserad åtkomst (RBAC):

  * Admin
  * CourseAdmin
  * Participant
  * External
* Roller skickas som claims i token
* Least privilege-principen används

## Bedömning:

God granularitet i behörigheter minskar risk för överprivilegierade konton.

---

## 3.3 Managed Identity

* Används för kommunikation mellan Azure-resurser
* Eliminierar behov av hårdkodade credentials

## Bedömning:

Mycket stark säkerhetskontroll som minskar risken för credential-läckage.

---

# 4. Nätverkssäkerhet

## 4.1 Virtual Network (VNet)

* Resurser är isolerade i ett virtuellt nätverk
* Intern kommunikation skyddas från publikt internet

## 4.2 Private Endpoints

* Azure SQL Database
* Azure Key Vault
* Azure Storage
* Azure OpenAI

är endast åtkomliga via privata endpoints.

## Bedömning:

Mycket hög säkerhetsnivå genom eliminering av publik exponering.

---

## 4.3 DDoS-skydd

* Plattformsskydd mot nätverksbaserade attacker

## Bedömning:

Skyddar mot volymbaserade attacker, men kompletterande WAF rekommenderas vid högre hotnivå.

---

# 5. Data- och lagringssäkerhet

## 5.1 Azure SQL Database

* Kryptering i vila och under transport
* Åtkomst via Managed Identity
* TLS 1.2+

## Bedömning:

Robust dataskydd med stark autentisering och kryptering.

---

## 5.2 Azure Blob Storage

* Kryptering av filer
* Begränsad åtkomst via SAS-token
* Ingen direkt klientåtkomst

## Bedömning:

God säkerhetsnivå, särskilt genom indirekt åtkomst via backend/CDN.

---

## 5.3 Dataförlustskydd

* Soft delete och versionering i storage
* Point-in-time restore i databasen

## Bedömning:

Stark återställningsförmåga vid incidenter.

---

# 6. Hemlighets- och nyckelhantering

## Azure Key Vault

* API-nycklar och secrets lagras centralt
* Åtkomst via Managed Identity
* Ingen känslig data i kod

## Bedömning:

Mycket stark kontroll över hemligheter och minimerad exponeringsrisk.

---

# 7. API- och applikationssäkerhet

## Backend (Azure App Service)

* HTTPS (TLS 1.2+)
* OAuth2 / OIDC
* Inputvalidering
* Rate limiting

## Bedömning:

Bra skydd mot vanliga API-attacker (t.ex. injection och brute force).

---

## Frontend (Azure Static Web Apps)

* Ingen känslig data lagras lokalt
* Tokenbaserad åtkomst till backend
* Entra ID-inloggning

## Bedömning:

Säker klientdesign, men beroende av korrekt tokenhantering.

---

# 8. AI-säkerhet (Azure OpenAI)

* API-nycklar skyddas i Key Vault
* Rate limiting för kostnadskontroll
* Loggning utan känslig data
* Stateful AI kräver kontrollerad lagring av konversationer

## Bedömning:

Funktionellt säkert, men AI-state kräver extra fokus på dataskydd och retention.

---

# 9. Asynkrona flöden

## Service Bus + Functions

* Meddelandebaserad kommunikation
* Retry och dead-letter queue
* Avkoppling mellan systemdelar

## Bedömning:

Ökar robusthet och minskar risk för direkt systempåverkan vid fel.

---

# 10. Loggning och övervakning

* Azure Monitor
* Application Insights
* request-id och user-id spårning

## Bedömning:

Mycket god spårbarhet, vilket stödjer felsökning och incidenthantering.

---

# 11. Hot- och riskanalys

## Identifierade risker

| Risk                | Bedömning | Åtgärd                    |
| ------------------- | --------- | ------------------------- |
| Tokenstöld          | Medel     | Kortlivade tokens + HTTPS |
| API-missbruk        | Låg/medel | Rate limiting             |
| Dataexponering      | Låg       | Private Endpoints         |
| AI-kostnadsattacker | Medel     | Quotas + rate limiting    |
| Loggexponering      | Låg       | Ingen känslig data i logs |

---

# 12. Samlad bedömning

Infrastrukturen har:

* Stark identitets- och åtkomstkontroll
* God nätverksisolering
* Kryptering i alla lager
* Säker hemlighetshantering
* God spårbarhet och loggning
* Asynkron arkitektur som minskar systemkoppling

## Slutsats

Säkerhetsnivån bedöms som **hög för ett skolprojekt med molnbaserad arkitektur**, med vissa förbättringsområden inom AI-state governance och avancerat WAF-skydd.

---

# 13. Dokumenterade identifierade risker och vidtagna åtgärder

## 13.1 Identifierade risker

### 1. Tokenstöld eller session hijacking

* Risk för att åtkomsttoken kan missbrukas vid klientkompromiss

### 2. API-missbruk och överbelastning

* Risk för överdrivna anrop mot backend eller AI-tjänster

### 3. Exponering av känslig data

* Risk vid felaktig loggning eller felkonfigurerad åtkomst

### 4. AI-kostnadseskalering

* Risk för höga kostnader vid oavsiktlig eller illvillig användning

### 5. Felaktig åtkomst till interna resurser

* Risk om nätverksisolering eller RBAC konfigureras fel

---

## 13.2 Vidtagna åtgärder

### 1. Skydd mot tokenstöld

* HTTPS (TLS 1.2+) används överallt
* Kortlivade access tokens
* MFA via Entra ID

---

### 2. Skydd mot API-missbruk

* Rate limiting på backend
* Autoskalning i App Service
* Begränsade instanser i produktion

---

### 3. Skydd mot dataexponering

* Ingen känslig data loggas
* Secrets lagras i Key Vault
* Least privilege via RBAC

---

### 4. Skydd mot AI-kostnadseskalering

* Rate limiting på AI-anrop
* Begränsning av samtidiga sessioner
* Centraliserad loggning av AI-användning

---

### 5. Skydd av interna resurser

* Private Endpoints för alla centrala resurser
* Virtual Network isolering
* Managed Identity istället för credentials