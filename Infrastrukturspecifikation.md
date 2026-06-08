# Infrastrukturspecifikaktion

## 🧩 Plattform

* **Azure:** Microsoft Azure (hosting, databas, nätverk)
* **Azure:** Azure Static Web Apps (hosting av frontend med UI för kurser, tester och AI-interaktion, global distribution och CI/CD)
* **Azure:** Azure Front Door (global distribution och caching av frontend och videoinnehåll)
* **Azure:** Azure App Service (hosting av backend sker i Azure App Service med ansvar för drift, patchning, autoskalning och säker åtkomst via HTTPS, inklusive Managed Identity-integration)
* **Azure:** Azure Functions (serverless workers för Service Bus och bakgrundsjobb såsom e-post och notifieringar)
* **Azure:** Azure Service Bus (asynkrona köer för e-post och andra meddelandeflöden)
* **Azure:** Exchange Online (e-posthantering)
* **Azure:** Azure OpenAI (AI-integration för chat, personas och intelligenta funktioner)
* **Azure:** Azure SQL Database (relationsdatabas för applikationens data)
* **Azure:** Azure Blob Storage (filer och video)
* **Azure:** Microsoft Entra ID (SSO och identitetshantering)
* **Azure:** Managed Identity (säker autentisering mellan tjänster utan hårdkodade credentials)
* **Azure:** Azure Key Vault (hantering av hemligheter och API-nycklar)
* **Azure:** Azure Virtual Network (VNet) & Private Endpoints (nätverksisolering och säker åtkomst till interna resurser som SQL, Storage och Key Vault)
* **Azure:** Azure Monitor & Application Insights (loggning och övervakning)
* **Azure:** CI/CD via GitHub Actions (bygg, test och deployment-flöde)
* **Java:** Applikation (Frontend + Backend) samt integrationer med Azure-tjänster

---

## 🌐 Azure Static Web Apps

* **Syfte:**
  Hosting av frontend (UI för kurser, tester och AI-interaktion) med global distribution och integrerad CI/CD.

* **Azure:**

  * Hosting av statisk frontend (HTML, CSS, JavaScript)
  * Global distribution med låg latency
  * Automatisk deployment via CI/CD (GitHub Actions)
  * HTTPS (TLS 1.2+) som standard
  * Routing för SPA (Single Page Application)
  * CDN används som primär leveranskanal för videofiler för att säkerställa global prestanda och effektiv distribution av media

* **Frontend (JavaScript):**

  * UI för kurser, tester och AI-chatt
  * Hantering av applikationsstate (session, användare, vyer)
  * Anrop till backend-API:er via REST/JSON
  * Hantering av tokens från Entra ID

* **Säkerhet:**

  * Autentisering via Entra ID (OAuth2 / OpenID Connect)
  * MFA via tenant
  * Tokenbaserad åtkomst till backend
  * Ingen känslig data lagras i frontend
  * All kommunikation via HTTPS

* **Integration:**

  * Backend via Azure App Service
  * Autentisering via Entra ID
  * AI-funktioner via Azure OpenAI (via backend)
  * Data från Azure SQL Database och Blob Storage (via backend)

* **CI/CD:**

  * Automatisk build och deployment vid kodändring
  * Koppling till development och produktionsmiljö

* **Begränsning:**

  * Innehåller endast frontend-logik
  * Kräver backend (App Service) för all affärslogik och datahantering

---

### 🖥 Azure App Service

* **Syfte:** 
  Hostning av backend sker i Azure App Service med ansvar för drift, patchning, autoskalning och säker åtkomst via HTTPS, inklusive Managed Identity-integration mot Azure SQL Database, Service Bus, Blob Storage och Key Vault.


* **Ansvarsområden:**

  * **Azure:**

    * Drift och patchning av OS
    * Autoskalning baserat på belastning
    * Hantering av TLS/HTTPS och routing

  * **Java:**

    * Implementera API-logik och endpoints
    * Hantera stateful sessioner och applikationslogik
    * Optimera resursanvändning för prestanda och kostnad

* **Säkerhet:**

  * Managed Identity för säker åtkomst mot SQL Database, Service Bus, Azure OpenAI, Blob Storage och Azure Key Vault
  * TLS 1.2+
  * API-autentisering via Entra ID / OAuth2
  * Loggning av `request-id` och `user-id`

* **Skalning & belastning:**

  * Horisontell skalning med flera instanser vid hög trafik

* **Integrationer:**

  * Kopplad till Azure SQL Database
  * Integrerad med Application Insights och Azure Monitor
  * Använder Blob Storage för filer och video
  * Integreras med AI-tjänster via Azure OpenAI
  * Service Bus
  * Azure Key Vault

---

## 🌍 Azure Front Door (CDN för media och filer)

* **Syfte:**
  Tillhandahålla global CDN-distribution för statiska filer och media (främst video och dokument) från Azure Blob Storage för att säkerställa snabb och skalbar leverans till användare oavsett geografisk plats.

* **Azure:**

  * Azure Front Door används som CDN-lager för distribution av mediafiler
  * Integreras med Azure Blob Storage som origin för video och filer
  * Edge-caching av statiska mediaresurser (t.ex. video, kursmaterial, PDF:er)
  * Global distribution via närmaste edge-nod för minskad latency
  * HTTPS (TLS 1.2+) för säker leverans av innehåll
  * Optimerad bandbreddsanvändning genom caching vid edge

* **Frontend (JavaScript):**

  * Hämtar video- och filresurser direkt via CDN-URL:er
  * Ingen direkt backend-interaktion krävs för filleverans
  * Snabb uppspelning av video genom edge-cached innehåll

* **Säkerhet:**

  * HTTPS (TLS 1.2+) för all mediaöverföring
  * Begränsad åtkomst till Blob Storage via kontrollerade CDN-endpoints
  * SAS-token (Shared Access Signature) används för säker och tidsbegränsad åtkomst till Blob Storage-resurser
  * Ingen exponering av interna lagringskonton direkt mot klient

* **Integration:**

  * Azure Blob Storage (origin storage för video och filer)
  * Azure Static Web Apps (frontend konsumerar CDN-resurser)
  * Azure App Service (backend kan ladda upp och hantera filer)
  * Azure Monitor för spårning av trafik och cache-hit ratio

* **Prestanda & skalning:**

  * Global edge-caching för låg latency video-streaming
  * Avlastar backend och Blob Storage från upprepade nedladdningar
  * Skalar automatiskt med användartrafik utan påverkan på backend
  * Optimerad leverans för stora filer och video-innehåll

---


## 🗄 Azure SQL Database

* **Syfte:**
  Tillhandahålla en skalbar, säker och högtillgänglig relationsdatabas för lagring av applikationens data (kurser, användare, testresultat, AI-interaktioner m.m.).

* **Azure:**

  * Drift, patchning och hög tillgänglighet (SLA)
  * Automatisk backup och point-in-time restore
  * Kryptering av data i vila och under transport
  * Skalning av prestanda vid behov
  * Övervakning via Azure Monitor och Application Insights

* **Java:**

  * Databasaccess (queries och transaktioner)
  * Datamodell och struktur
  * Optimering av prestanda

* **Säkerhet:**

  * Åtkomst via Managed Identity (ingen hårdkodad credentials)
  * Azure AD-autentisering (Entra ID)
  * TLS 1.2+ för all kommunikation
  * Least privilege för databasanvändare

* **Integration:**

  * Används av backend via Azure App Service
  * Loggning via Application Insights
  * Säker åtkomst via Managed Identity

---

## 💾 Backup

* **Syfte:**
  Säkerställa att all applikationsdata kan återställas snabbt och säkert vid fel, incidenter eller dataförlust.

* **Azure:**

  * **Azure SQL Database** använder inbyggd automatiserad backup med point-in-time restore (PITR), vilket möjliggör återställning till valfri tidpunkt inom retention-perioden.
  * **Azure Blob Storage** har inbyggd dataredundans versioning/soft delete, vilket skyddar mot oavsiktlig radering eller korruption av filer.
  * Backup- och återställningsmekanismer är fullt hanterade av Azure och kräver ingen egen backup-infrastruktur för applikationslagret.

* **CI/CD:**

  * Applikationen återställs via **GitHub Actions deployment pipelines** snarare än traditionella backups.
  * Infrastruktur och kod är versionsstyrd, vilket gör att en stabil version alltid kan deployas om vid behov.
  * Rollback sker genom tidigare commits eller release tags, vilket ger mer robust och reproducerbar återställning än klassisk serverbackup.

* **Återställning:**

  * Databas kan återställas via point-in-time restore i Azure SQL Database.
  * Filer kan återställas via versioner eller soft delete i Blob Storage.
  * Applikationen återställs genom att redeploya en tidigare version via CI/CD-pipelinen.

---

## 📦 Azure Blob Storage

* **Syfte:**
  Lagra och hantera filer och media (t.ex. dokument, bilder och video) på ett skalbart och kostnadseffektivt sätt.

* **Azure:**

  * Skalbar lagring av ostrukturerad data
  * Hög tillgänglighet och redundans
  * Kryptering av data i vila och under transport
  * Övervakning via Azure Monitor och Application Insights

* **Java:**

  * Hantera uppladdning och nedladdning av filer
  * Generera säkra åtkomstlänkar (SAS-tokens)
  * Hantera metadata kopplat till filer

* **Säkerhet:**

  * Åtkomst via Managed Identity (ingen hårdkodad credentials)
  * Azure AD-autentisering (Entra ID)
  * TLS 1.2+ för all kommunikation
  * Begränsad åtkomst via roller och policies

* **Integration:**

  * Används av backend via Azure App Service
  * Lagring av video och filer kopplade till kurser
  * Videoinnehåll levereras via CDN för frontend
  * Blob Storage exponeras inte direkt mot klient, utan nås via CDN.
  * Videoinnehåll cachelagras via CDN för att minimera belastning och latens
  * Loggning via Application Insights
  * Säker åtkomst via Managed Identity

## 🛡 Säkerhet

* **Syfte:**
  Skydda system, data och användare genom stark autentisering, säker kommunikation och skydd mot attacker.

* **Azure:**

  * SSO och MFA via **Entra ID** (obligatoriskt)
  * Conditional Access för betrodda regioner och blockering av riskinloggningar
  * **Azure Virtual Network (VNet)** används för att isolera och segmentera resurser inom en säker nätverkszon
  * **Private Endpoints** används för att säkerställa att trafik till Azure-tjänster (SQL Database, Azure OpenAI, Key Vault och Storage) sker över privat nätverk och inte exponeras publikt
  * **Azure DDoS Protection** skyddar mot distribuerade överbelastningsattacker på nätverksnivå
  * Hemligheter (API-nycklar) lagras säkert i **Azure Key Vault**
  * **Managed Identity** används för säker autentisering mot Azure-tjänster (Service Bus, SQL Database, Azure OpenAI, Key Vault, Blob Storage) utan hårdkodade credentials
  * Loggning och övervakning via **Azure Monitor & Application Insights**

* **Java:**

  * OAuth2 / OpenID Connect och token-baserad autentisering (Bearer)
  * Token-validering och auktorisering via roller/claims
  * Inputvalidering och säker kod (skydd mot injektionsattacker)
  * Rate limiting och throttling för att skydda mot överbelastning

* **Säkerhetskrav:**

  * All kommunikation ska ske via HTTPS (TLS 1.2+)
  * API:er ska vara skyddade via OAuth2 / OpenID Connect
  * Rate limiting och throttling ska vara konfigurerat för att skydda mot överbelastning
  * Alla API-anrop ska inkludera:

    * `request-id`
    * `user-id`
  * Åtkomst styrs enligt principen “least privilege”

## Managed Identity

* **Syfte:**
  Möjliggöra säker autentisering mellan Azure-tjänster utan hantering av credentials.

* **Azure:**

  * Automatisk identitet kopplad till resurser (App Service)
  * Hantering av autentisering mot andra Azure-tjänster
  * Rotation av credentials hanteras automatiskt
  * Övervakning via Azure Monitor och Application Insights

* **Java:**

  * Använda Managed Identity för åtkomst till Azure-resurser
  * Ingen hantering av hemligheter i kod
  * Implementera autentisering via Azure SDK

* **Säkerhet:**

  * Ingen exponering av credentials
  * Åtkomst styrs via Entra ID och RBAC
  * Least privilege-principen

* **Integration:**

  * Används för åtkomst till Azure SQL Database, Azure OpenAI, Key Vault, Service Bus och Blob Storage
  * Integrerad med Azure App Service
  * Loggning via Application Insights

## Azure Key Vault

* **Syfte:**
   Säker lagring och hantering av hemligheter såsom API-nycklar och certifikat, inklusive anslutningssträngar, autentiseringsuppgifter och andra känsliga konfigurationsvärden.

* **Azure:**

  * Säker lagring av hemligheter, certifikat och API-nycklar
  * Kryptering och åtkomstkontroll
  * Versionshantering av hemligheter
  * Övervakning via Azure Monitor och Application Insights

* **Java:**

  * Hämta hemligheter vid behov (runtime)
  * Ingen lagring av credentials i kod eller konfiguration
  * Hantera fallback och fel vid åtkomst

* **Säkerhet:**

  * Åtkomst via Managed Identity (ingen hårdkodad credentials)
  * Azure AD-autentisering (Entra ID)
  * Least privilege för åtkomst till secrets

* **Integration:**

  * Används av backend via Azure App Service
  * Integrerad med alla tjänster som kräver hemligheter (t.ex. SQL Database, Service Bus, OpenAI)
  * Loggning via Application Insights
  * Säker åtkomst via Managed Identity

## Backend & integrationer

* **Syfte:**
  Tillhandahålla stabil backend-logik samt säkra och skalbara integrationer med externa och interna tjänster.

* **Azure:**

  * Databashantering via Azure SQL Database
  * Fillagring och mediahantering via Azure Blob Storage
  * Hosting av backend via Azure App Service

* **Java:**

  * Implementation av API-logik och affärsregler
  * Säker och effektiv databasaccess
  * Filhantering för upload och download

  * Integration med:

    * Microsoft Entra ID för autentisering och auktorisering
    * Exchange Online för e-posthantering
    * AI-tjänster för intelligent funktionalitet

* **Integrationer & flöden:**

  * Säker kommunikation mellan tjänster via API:er
  * Autentisering och behörighetskontroll via Entra ID
  * Datautbyte med externa system och tjänster
  * Skalbar arkitektur för att möjliggöra framtida integrationer

## Entra ID-struktur

* **Syfte:** Säkerställa centraliserad och säker identitetshantering med autentisering och auktorisering via Entra ID, inklusive stöd för SSO, MFA och rollbaserad åtkomst till applikationens resurser.

* **Tenant:** `CampusMolndal.onmicrosoft.com`

* **Roller (anpassade efter systemet):**

  * `Admin`
  * `CourseAdmin` (Kursansvarig)
  * `Participant` (Deltagare)
  * `External`

* **Rollbeskrivningar:**

  * **Admin:** Full åtkomst till systemet
  * **CourseAdmin:** Hantera kurser, material och tester
  * **Participant:** Delta i kurser och genomföra tester
  * **External:** Begränsad åtkomst

* **Övrigt:**

  * App registrations för både frontend och backend i Entra ID för att hantera autentisering och åtkomst
  * MFA (Multi-Factor Authentication) är obligatoriskt för alla användare
  * Roller och behörigheter definieras i Entra ID och skickas som claims i token
  * Tokens används för att identifiera användare och styra åtkomst till API:er
  * Stöd för OAuth2 / OpenID Connect

## 📧 Exchange Online-konfiguration

**Syfte:** Säkerställa tillförlitliga och skalbara e-postutskick genom asynkrona kö-baserade flöden med Azure Service Bus, samtidigt som säkerhet och spårbarhet upprätthålls.

* **Systemkonton:**

  * `no-reply@CampusMolndal.onmicrosoft.com`
  * `support@CampusMolndal.onmicrosoft.com`

* **Funktionalitet:**

  * Automatiska e-postutskick vid:

    * registrering
    * avklarat test
    * slutförd kurs

* **Teknisk lösning:**

  * Backend triggar e-post via API
  * Backend skickar e-postjobb till Azure Service Bus

* **Säkerhet:**

  * SPF, DKIM och DMARC konfigurerade för att verifiera avsändare
  * Säker hantering av autentiseringsuppgifter (t.ex. API-nycklar via Azure Key Vault)

## 📨 Azure Service Bus

* **Syfte:**
  Hantera asynkrona meddelandeflöden för att avlasta backend och möjliggöra skalbar och robust kommunikation (t.ex. e-postutskick och notifieringar, samt ifall ett mail inte lyckas att levereras påverkar det inte användarupplevelsen).

* **Azure:**

  * Drift, patchning och hög tillgänglighet (SLA)
  * Kö-baserad meddelandehantering
  * Inbyggd retry och dead-letter queue
  * Skalbar hantering av meddelandeflöden
  * Övervakning via Azure Monitor och Application Insights

* **Java:**

  * Skicka meddelanden till köer
  * Konsumera och processa meddelanden
  * Hantera fel, retries och idempotens

* **Azure Functions (Worker):**

  * Azure Functions används som **worker för Azure Service Bus**
  * Konsumerar meddelanden asynkront från köer
  * Kör bakgrundsprocesser utan att belasta backend
  * Hanterar exempelvis:

    * e-postutskick via Exchange Online
    * notifieringar
    * andra asynkrona jobb och bearbetningar
  * Möjliggör serverless skalning baserat på kö-belastning

* **Säkerhet:**

  * Åtkomst via Managed Identity (ingen hårdkodad credentials)
  * Azure AD-autentisering (Entra ID)
  * TLS 1.2+ för all kommunikation
  * Least privilege för åtkomst till köer

* **Integration:**

  * Används för e-postflöden via Exchange Online
  * Azure Functions agerar worker för att processa Service Bus-meddelanden
  * Integrerad med backend via Azure App Service
  * Loggning via Application Insights
  * Säker åtkomst via Managed Identity


## 🤖 Azure OpenAI

* **Syfte:** Ge användarna interaktiva AI-funktioner och intelligenta svar via **Azure OpenAI**, samtidigt som säkerhet, kostnadskontroll och spårbarhet upprätthålls.

* **Infrastruktur & Azure:**

  * AI-tjänster hanteras via **Azure OpenAI**
  * API-nycklar lagras säkert i **Azure Key Vault**
  * API:er ska vara stateful för att komma ihåg historik mellan anrop
  * Loggning av AI-anrop utan att lagra känslig användardata
  * Rate limiting för att kontrollera kostnader
  * Möjlighet att i framtiden lägga till text-to-speech / speech-to-text

* **Java-ansvar:**

  * Prompt-hantering, AI-konversationer och persona-konfigurationer via administrationspanelen
  * Kontextuell koppling till kursinnehåll
  * Stateful chat-logik via `/aiconversation`-endpoint för att säkerställa korrekt AI-svar baserat på tidigare interaktioner

---

## 🔄 CI/CD (GitHub Actions)

* **Syfte:**
  Automatisera bygg, test och deployment av applikation, frontend och AI-komponenter för en snabb och säker leveransprocess.

* **Plattform:**

  * CI/CD-pipelines via **GitHub Actions**

* **Azure:**

  * Tillhandahåller miljöer och deployments
  * Deployment-mål inkluderar Azure Static Web Apps (frontend) och Azure App Service (backend)
  * Säker hantering av hemligheter via Azure Key Vault

* **Java:**

  * Strukturera projekt för modulär bygg och test
  * Implementera automatiska tester (enhetstester och integrationstester)
  * Säkerställa att kod som pushas till repository är redo för deployment utan manuella steg

* **Process & flöde:**

  * Automatisk build och test vid varje kodändring
  * Kontinuerlig integration för att tidigt upptäcka fel
  * Kontinuerlig deployment till dev- och produktionsmiljöer
  * Tydlig koppling mellan kodändringar och driftsatt version

---

## 📊 Azure Monitor & Application Insights

* **Syfte:**
  Möjliggöra centraliserad loggning, övervakning och analys av applikationens hälsa, prestanda och användning.

* **Azure:**

  * Insamling av metrics och loggar (applikation, infrastruktur)
  * Realtidsövervakning och dashboards
  * Larm och notifieringar vid incidenter
  * Distribuerad tracing och prestandaanalys

* **Java:**

  * Skicka loggar, metrics och traces (t.ex. request-id, user-id)
  * Instrumentera applikationen för prestanda och felspårning
  * Logga API-anrop, fel och användarhändelser

* **Säkerhet:**

  * Åtkomst via Entra ID och RBAC
  * Ingen loggning av känslig data
  * Säker hantering av loggdata

* **Integration:**

  * Integrerad med Azure App Service, SQL Database, Service Bus och övriga tjänster
  * Central loggning via Application Insights
  * Används för felsökning, övervakning och incidenthantering

---

## 📊 SLA & tillgänglighet

* **Syfte:** Säkerställa hög tillgänglighet och stabil drift av applikationen via **Azure App Service** med snabba API-svar och robust felhantering.

* **Azure:** Drift sker via **Azure App Service** med inbyggd redundans och automatisk hantering av OS, patchning, TLS/HTTPS, autoskalning.

* **Ansvarsområden:**

  * **Azure:**

    * SLA
    * Drift och infrastruktur, inklusive autoskalning
    * Backup och restore
    * Övervakning via **Azure Monitor & Application Insights** (CPU, minne, lagring, nätverk och tjänstefel)

  * **Java:**

    * Stabil applikation med snabba API-svar
    * Robust felhantering och retry-/timeout-logik
    * Stöd för skalning

* **Tillgänglighet & drift:**

  * Automatisk omstart vid fel
  * Backup och restore av app och databas
  * Kontinuerlig övervakning av App Service-instans, SQL Database och Blob Storage, samt övriga tjänster.
  * Loggning av incidenter och larm till MOV-teamet

* **MOV-teamets ansvar:**
  Övervaka loggar, köer, pipelines och incidenter. Traditionell serverdrift hanteras av Azure.

---

## 📈 Skalning

* **Syfte:**
  Säkerställa att applikationen kan hantera hög och varierande belastning utan att påverka prestanda eller användarupplevelse.

* **Azure:**

  * Autoskalning via **Azure App Service** och **Azure SQL Database**
  * Horisontell skalning med flera instanser av API-applikationen
  * Rate limiting på API och AI-anrop för att skydda mot överbelastning och kostnadsökningar

* **Java:**

  * Stateful API med effektiv kod utan flaskhalsar
  * Robust hantering av samtidiga användare och belastningstoppar

* **Specifika belastningar:**

  * AI-chatt → hög och varierande belastning
  * Tester → många samtidiga användare


---

## 🔍 Spårbarhet & loggning

* **Syfte:** Möjliggöra spårbarhet mellan krav, API och testfall samt stödja felsökning, uppföljning och incidenthantering.

* **Krav på requests:**

  * Alla API-anrop ska innehålla:

    * `request-id`
    * `user-id` (från token)

* **Loggning:**

  * API-anrop (endpoint, statuskod, svarstid)
  * Användarhändelser (CRUD, testresultat, AI-interaktion)
  * Fel och avvikelser
  * `request-id` och `user-id` för spårbarhet

* **Azure:**

  * Central logghantering via **Application Insights**
  * Integration med **Azure Monitor** för analys och övervakning

* **Audit & incidenter:**

  * Audit-loggar för administrativa ändringar (inklusive AI-personas)
  * Larmnivåer och notifieringar för incidenter ska definieras
  * Loggar används för snabb felsökning och incidenthantering

* **Användning av loggar:**

  * Felsökning och incidentanalys
  * Verifiering av krav (krav → API → utfall)
  * Testning och uppföljning av systembeteende

---

### Beroenden till Javagruppen

### Autentisering

* Azure tillhandahåller Entra ID och App Registrations
* Java implementerar OAuth2/OIDC och tokenhantering

### API

* Azure exponerar API och skyddas genom App Registration i Microsoft Entra ID.
* Java implementerar endpoints enligt kravspec

### Databas

* Azure ansvarar för drift
* Java ansvarar för queries och optimering

### Storage

* Azure tillhandahåller Blob Storage
* Java hanterar filuppladdning och hämtning

### Loggning & spårbarhet

* Java skickar loggar (request-id, user-id)
* Azure lagrar och analyserar via Application Insights

### AI

* Azure tillhandahåller AI-tjänster
* Java hanterar logik och konversation

### E-post

* Azure tillhandahåller Exchange Online
* Java triggar utskick baserat på händelser

### CI/CD & deployment

* Azure tillhandahåller pipelines, miljöer och säker hantering av hemligheter
* Java bygger, testar och deployar kod via pipelines

### Säkerhet & hemligheter

* Azure hanterar Key Vault och Managed Identity
* Java använder dessa för säker åtkomst till resurser

### Skalning & belastning

* Azure hanterar autoskalning och rate-limiting
* Java implementerar stateful logik och hanterar samtidiga användare

---

## Tekniska krav på Java

* Stateful API
* Tokenhantering (access/refresh tokens)
* Implementera endpoints enligt API-kontrakt
* Hantera `request-id` i alla anrop
* Retry- och timeout-logik
* Strukturerad loggning
* Säker och effektiv databasåtkomst

## ✅ Sammanfattning

* **Azure:** Ansvarar för hela molnplattformen inklusive infrastruktur, säkerhet, drift och övervakning via **Azure Monitor** och **Application Insights**. Frontend hostas i **Azure Static Web Apps** med global distribution och CI/CD, medan backend körs i **Azure App Service** med autoskalning, HTTPS och Managed Identity. **Azure Front Door** används som CDN-lager för distribution av mediafiler.
 **Azure SQL Database** för relationsdata, **Azure Blob Storage** för filer och media, **Azure Service Bus** och **Azure Functions** för asynkrona jobb (t.ex. e-post och notifieringar via **Exchange Online**), **Azure OpenAI** för AI-funktioner, **Microsoft Entra ID** för identitet och SSO/MFA, samt **Azure Key Vault** för hemlighetshantering.
  Nätverkssäkerhet hanteras via **Azure Virtual Network (VNet)** och **Private Endpoints**, och säkerhetsnivå förstärks med **Azure DDoS Protection**. Deployment och pipelines sker via **GitHub Actions (CI/CD)** för automatiserad build, test och deploy till dev- och produktionsmiljöer.

* **Java:** Ansvarar för backend-applikationen i **Azure App Service** samt frontend-applikationen via **Azure Static Web Apps (SWA)**. Backend omfattar affärslogik, stateful API:er och implementation av endpoints enligt API-kontrakt, medan frontend omfattar utveckling, deployment och drift av webbgränssnittet i SWA med integration mot backend-API:er och Entra ID-autentisering. Java hanterar integrationer mot Azure-tjänster såsom **Azure SQL Database** (data och transaktioner), **Blob Storage** (filer och media via säkra åtkomstlänkar), **Service Bus** (meddelandeflöden), **Azure OpenAI** (AI-konversationer och personas), samt **Exchange Online** (e-postflöden via backend-triggerade events). Java ansvarar även för autentisering och auktorisering via **Entra ID (OAuth2/OIDC, access/refresh tokens)**, samt strikt hantering av `request-id` och `user-id` för spårbarhet. Vidare implementeras robust felhantering (retry/timeout), rate limiting-stöd, samt optimering för hög samtidighet och belastning. All kod instrumenteras för loggning till **Application Insights**.


* **Frontend:** Byggs i **JavaScript** och hostas i **Azure Static Web Apps**. Den hanterar UI för kurser, tester och AI-interaktion, applikationsstate samt autentiseringstokens från Entra ID. All kommunikation sker via backend-API:er. Inledningsvis hade vi även distribuerat frontenden på en separat App Service. Vi insåg dock relativt snabbt att det var onödigt resurskrävande att köra frontend-applikationen där. Frontenden utför i praktiken inget tungt arbete, eftersom all bakomliggande logik och bearbetning hanteras av backenden. Därför valde vi att migrera frontenden till Azure Static Web Apps.


* **Azure Front Door (CDN):** används som ett globalt CDN-lager för att effektivt distribuera mediafiler och statiska resurser. Genom att leverera video och annat innehåll via CDN säkerställs låg latens, hög prestanda och snabb åtkomst för användare världen över. Vi övervägde även att konfigurera Front Door som en gemensam ingångsplattform för vår backend-applikation. Denna idé uppstod dock sent i projektet, när JIN24 redan hade färdigställt större delen av sin konfiguration. Ett införande av Front Door i det skedet hade inneburit extra arbete för dem, eftersom samtliga referenser till vår backend då hade behövt ersättas med Front Door-endpointen. Samtidigt krävs en giltig token för att autentisera sig mot backend-tjänsten, vilket innebär att säkerheten fortfarande är tillgodosedd.


* **Backend-integrationer:** All affärslogik och externa integrationer sker via Java-backend i App Service, som kommunicerar med databaser, storage, AI, e-post och kösystem via säkra Azure-tjänster.

* **CI/CD:** Automatiserad pipeline via **GitHub Actions** som hanterar build, test och deployment för frontend (Static Web Apps) och backend (App Service), med säker hantering av hemligheter via **Azure Key Vault**. Vi övervägde inledningsvis att använda Azure DevOps för att bygga upp vår CI/CD-pipeline. Vi insåg dock ganska snabbt att GitHub Actions var enklare att konfigurera och komma igång med. Eftersom vi behövde en välfungerande CI/CD-pipeline tidigt i projektet valde vi därför att använda GitHub Actions.


* **Beroenden:** Systemet är starkt beroende av korrekt integration mellan Java-backend och Azure-tjänster, samt säker tokenhantering via Entra ID. Event-driven flöden via Service Bus och Functions är centrala för skalbarhet och löskoppling.


👉 Tydlig ansvarsfördelning minskar risk och möjliggör snabbare utveckling av MVP  
👉 Infrastruktur och API är nu tydligt kopplade till systemets funktioner och krav