# Infrastrukturspecifikaktion

## 🧩 Plattform

* **Azure:** Microsoft Azure (hosting, databas, nätverk)
* **Azure:** Azure Static Web Apps (hosting av frontend med UI för kurser, tester och AI-interaktion, global distribution och CI/CD)
* **Azure:** Azure CDN / Azure Front Door (global distribution och caching av frontend och videoinnehåll, samt skydd som enda publika ingresspunkt)
* **Azure:** Azure App Service (hosting av backend sker i Azure App Service med ansvar för drift, patchning, autoskalning och säker åtkomst via HTTPS, inklusive Managed Identity-integration)
* **Azure:** Azure Functions (serverless workers för Service Bus och bakgrundsjobb såsom e-post och notifieringar)
* **Azure:** Azure API Management (API-exponering och säkerhet)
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
* **Azure:** CI/CD via Azure DevOps eller GitHub Actions (bygg, test och deployment)
* **Java:** Applikation (API + frontend) samt integrationer med Azure-tjänster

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
  * CDN används som primär leveranskanal för frontend och videofiler för att säkerställa global prestanda och effektiv distribution av media
  * CDN utgör även den enda publika ingresspunkten för frontend-applikationen, vilket innebär att all användartrafik till applikationen sker via CDN-lagret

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
  * Koppling till test- och produktionsmiljö
  * Versionsstyrning i linje med backend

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
    * Inbyggd backup och återställning av app-kod
    * Hantering av TLS/HTTPS och routing

  * **Java:**

    * Implementera API-logik och endpoints
    * Hantera stateful sessioner och applikationslogik
    * Optimera resursanvändning för prestanda och kostnad

* **Säkerhet:**

  * Managed Identity för säker åtkomst mot Azure SQL Database, Service Bus, Blob Storage och Azure Key Vault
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
  Säkerställa att applikation och data kan återställas snabbt och säkert vid fel, dataförlust eller incidenter.

* **Azure:**

  * Databaser i **Azure SQL Database** skyddas via inbyggda säkerhetskopior
  * **Azure App Service** och tillhörande filer säkerhetskopieras regelbundet via inbyggd backupfunktion
  * Backupdata lagras krypterat i **Blob Storage** för redundans
  * Säker och krypterad lagring av all backupdata och filer

* **Java:**

  * Transaktionshantering för att undvika inkonsistent data
  * Säker dataskrivning och felhantering

* **Återställning:**

  * Restore ska kunna utföras snabbt vid behov
  * Point-in-time restore för databasen
  * Återställning av App Service via backup eller deployment pipeline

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
  * Generera säkra åtkomstlänkar (t.ex. SAS tokens)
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
  * Nätverkssäkerhet ska implementeras med WAF (Web Application Firewall) och private endpoints
  * **Azure Virtual Network (VNet)** används för att isolera och segmentera resurser inom en säker nätverkszon
  * **Private Endpoints** används för att säkerställa att trafik till Azure-tjänster (t.ex. SQL Database, Key Vault och Storage) sker över privat nätverk och inte exponeras publikt
  * **Azure DDoS Protection** skyddar mot distribuerade överbelastningsattacker på nätverksnivå
  * Hemligheter (API-nycklar) lagras säkert i **Azure Key Vault**
  * **Managed Identity** används för säker autentisering mot Azure-tjänster (Service Bus, SQL Database, Key Vault, Blob Storage) utan hårdkodade credentials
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

  * Automatisk identitet kopplad till resurser (t.ex. App Service)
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

  * Används för åtkomst till Azure SQL Database, Key Vault, Service Bus och Blob Storage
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
  * API-exponering och hantering via Azure API Management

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

## 🌐 Azure API Management

* **Syfte:**
  Säker, standardiserad och spårbar kommunikation mellan klienter och backend via **Azure API Management**, med stöd för versionering, throttling, analys och spårbarhet.

* **Azure:**

  * Hosting och drift av API-gateway
  * API exponeras via Azure API Management och endast över HTTPS (TLS 1.2+)
  * JSON som standardformat
  * Rate limiting och throttling
  * Versionshantering av API (t.ex. `/api/v1/course`)
  * Analys och logging via **Application Insights** och **Azure Monitor**

* **Java:**

  * Implementera API-endpoints enligt kontrakt
  * Hantera request/response-logik
  * Skicka `request-id` och `user-id` för spårbarhet
  * Säkerställa kompatibilitet med versionering och throttling

* **Säkerhet:**

  * Token-baserad autentisering (OAuth2 / OpenID Connect via Entra ID)
  * TLS 1.2+
  * Least privilege-principen
  * Skydd mot överbelastning via rate limiting och throttling

* **Trafikhantering:**

  * Rate limiting per API eller klient
  * Throttling av samtidiga anrop
  * Möjlighet till caching och optimerad routing
  * Prioritering av kritiska endpoints

* **Spårbarhet & loggning:**

  * Alla API-anrop ska inkludera `request-id`
  * Loggning och metrics samlas centralt i **Application Insights** för felsökning och kravverifiering

* **Integration:**

  * Frontend och externa klienter kommunicerar via API Management
  * Backend-anrop går genom API Management för säkerhet och spårbarhet
  * Loggar används för analys, felsökning och incidenthantering

## Entra ID-struktur

* **Syfte:** Säkerställa centraliserad och säker identitetshantering med autentisering och auktorisering via Entra ID, inklusive stöd för SSO, MFA och rollbaserad åtkomst till applikationens resurser.

* **Tenant:** `företag.se`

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

  * `no-reply@företag.se`
  * `support@företag.se`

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
  * Deployment-mål inkluderar Azure App Service, Azure SQL Database och Azure Blob Storage
  * Säker hantering av hemligheter via Azure Key Vault

* **Java:**

  * Strukturera projekt för modulär bygg och test
  * Implementera automatiska tester (enhetstester och integrationstester)
  * Säkerställa att kod som pushas till repository är redo för deployment utan manuella steg

* **Process & flöde:**

  * Automatisk build och test vid varje kodändring
  * Kontinuerlig integration för att tidigt upptäcka fel
  * Kontinuerlig deployment till test- och produktionsmiljöer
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

* **Syfte:** Säkerställa hög tillgänglighet och stabil drift av applikationen via **Azure App Service** och **Azure SQL Database**, med snabba API-svar och robust felhantering.

* **Azure:** Drift sker via **Azure App Service** och **Azure SQL Database**, med inbyggd redundans och automatisk hantering av OS, patchning, TLS/HTTPS, autoskalning och backup.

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
  * Kontinuerlig övervakning av App Service-instanser, SQL Database och Blob Storage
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
  * Videoinnehåll → lagras i Blob Storage (App Service kan hantera små mängder video initialt, CDN/Front Door behövs inte för MVP)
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

* Azure tillhandahåller Entra ID och app registrations
* Java implementerar OAuth2/OIDC och tokenhantering

### API

* Azure exponerar API via API Management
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

* **Azure:** Ansvarar för infrastruktur, drift och övervakning av plattformen via **Azure Monitor** och **Application Insights**, hosting av backend och frontend via **Azure App Service**, säkerhet inklusive autentisering och auktorisering via **Managed Identity**, hantering av hemligheter via **Azure Key Vault**, lagring och hantering av applikationsdata via **Azure SQL Database**, hantering av asynkrona meddelandeflöden och skalbar e-posthantering via **Exchange Online** och **Azure Service Bus**, identitetshantering via **Entra ID** och MFA, exponering och styrning av API:er via **Azure API Management**, stöd för AI-tjänster via **Azure OpenAI**, lagring och hantering av filer och media i **Blob Storage**, samt konfiguration och drift av **CI/CD** via **Azure DevOps Pipelines** för automatiserad bygg, test och deployment till test- och produktionsmiljöer av applikation och AI-komponenter.
* **Java:** Ansvarar för applikationens backend och frontend, implementering av affärslogik, stateful API och endpoints enligt API-kontrakt, integrationer med **Azure-tjänster** inklusive **Azure SQL Database** för datahantering, **Blob Storage** för filer och media, **Azure Key Vault** för hemligheter, **Azure Service Bus** och **Exchange Online** för asynkrona meddelandeflöden och e-post, samt **Azure OpenAI** för AI-konversationer och personas. Hantering av autentisering och token-baserad auktorisering via **Entra ID** (OAuth2/OIDC, access/refresh tokens), säker databasåtkomst, fil- och mediabehandling, loggning och spårbarhet (`request-id` och `user-id`) för felsökning och kravuppföljning, robust felhantering med retry- och timeout-logik, optimering för samtidiga användare och hög belastning, samt utnyttjande av **CI/CD** via **Azure DevOps Pipelines** för automatiserad build, test och deployment till **test- och produktionsmiljöer**.
* **CDN:** App Service kan hantera initial trafik och videofiler; CDN kan läggas till i nästa fas om belastning ökar
* **Beroenden:** korrekt integration mellan Java och Azure-tjänster är kritisk

👉 Tydlig ansvarsfördelning minskar risk och möjliggör snabbare utveckling av MVP  
👉 Infrastruktur och API är nu tydligt kopplade till systemets funktioner och krav