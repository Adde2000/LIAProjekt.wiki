# Infrastrukturspecifikaktion

## 🧩 Plattform

* **Azure:** Microsoft Azure (hosting, databas, nätverk)
* **Azure App Service:** Hosting av backend-API och frontend, autoskalning, TLS/HTTPS, routing, backup av applikationskod
* **Azure:** Azure SQL Database (relationsdatabas för applikationens data)
* **Azure:** Microsoft Entra ID (SSO och identitetshantering)
* **Azure:** Exchange Online (e-posthantering)
* **Azure:** Azure Service Bus (asynkrona köer för e-post och andra meddelandeflöden)
* **Azure:** Azure API Management (API-exponering och säkerhet)
* **Azure:** Azure Key Vault (hantering av hemligheter och API-nycklar)
* **Azure:** Managed Identity (säker autentisering mellan tjänster utan hårdkodade credentials)
* **Azure:** Azure Monitor & Application Insights (loggning och övervakning)
* **Azure:** Blob Storage (filer och video)
* **Azure:** Azure OpenAI (AI-integration för chat, personas och intelligenta funktioner)
* **Azure:** CI/CD via Azure DevOps eller GitHub Actions (bygg, test och deployment)
* **Java:** Applikation (API + frontend) samt integrationer med Azure-tjänster


---

### 🖥 Azure App Service

* **Syfte:** Hosting av backend-API och frontend som tillhandahåller användargränssnittet (kurser, tester, AI-interaktion)  
App Service ansvarar för drift, patchning, autoskalning, TLS/HTTPS och säker åtkomst via Managed Identity mot Azure SQL Database och Key Vault.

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

  * Managed Identity för säker åtkomst mot Azure SQL Database och Azure Key Vault
  * TLS 1.2+
  * API-autentisering via Entra ID / OAuth2
  * Loggning av `request-id` och `user-id`

* **Skalning & belastning:**

  * Horisontell skalning med flera instanser vid hög trafik
  * Kan hantera initial MVP-trafik och små videofiler utan CDN
  * Front Door/CDN kan läggas till senare vid behov

* **Integrationer:**

  * Kopplad till Azure SQL Database
  * Integrerad med Application Insights och Azure Monitor
  * Använder Blob Storage för filer och video
  * Integreras med AI-tjänster via Azure OpenAI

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

## 🌐 API & kommunikation

* **Syfte:**
  Säker, standardiserad och kontrollerad kommunikation mellan klienter och backend via **Azure API Management**.

* **API:**
  Exponeras via **Azure API Management** och endast över **HTTPS (TLS 1.2+)**.

* **API-stöd:**

  * JSON som standardformat
  * Versionshantering (t.ex. `/api/v1/course`)

* **Säkerhetskrav:**

  * OAuth2 / OpenID Connect via Entra ID
  * Token-baserad autentisering

* **Trafikhantering:**

  * Rate limiting och throttling via API Management

* **Spårbarhet:**

  * Alla API-anrop ska inkludera:

    * `request-id` (för spårbarhet)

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

---

## 🛡 Säkerhet

* **Syfte:**
  Skydda system, data och användare genom stark autentisering, säker kommunikation och skydd mot attacker.

* **Azure:**

  * SSO och MFA via **Entra ID** (obligatoriskt)
  * Conditional Access för betrodda regioner och blockering av riskinloggningar
  * Nätverkssäkerhet ska implementeras med WAF (Web Application Firewall) och private endpoints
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

## 🧱 Entra ID-struktur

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
---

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

  * Backend triggar e-post via SMTP eller API
  * Backend skickar e-postjobb till Azure Service Bus

* **Säkerhet:**

  * SPF, DKIM och DMARC konfigurerade för att verifiera avsändare
  * Säker hantering av autentiseringsuppgifter (t.ex. API-nycklar via Azure Key Vault)

---

## 🤖 AI-integration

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

---

## 🔄 CI/CD (Continuous Integration / Continuous Deployment)

* **Syfte:**
  Automatisera bygg, test och deployment av applikation, frontend och AI-komponenter för en snabb och säker leveransprocess.

* **Plattform:**

  * CI/CD-pipelines via Azure DevOps Pipelines

* **Azure:**

  * Tillhandahåller pipelines, miljöer och deployments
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

## 🔗 Beroenden till Javagruppen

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

Perfekt! Här är en uppdaterad och mer komplett version av meningen med CI/CD inkluderat:

* **Azure:** ansvarar för infrastruktur, drift och övervakning av plattformen, säkerhet inklusive autentisering, auktorisering och hantering av hemligheter, identitetshantering via Entra ID och MFA, exponering och styrning av API:er via API Management, stöd för AI-tjänster via Azure OpenAI, lagring och hantering av filer och media i Blob Storage, skalbar och tillförlitlig e-posthantering via Exchange Online med asynkrona köflöden och spårbarhet, samt konfiguration och drift av CI/CD-pipelines för automatiserad bygg, test och deployment av applikation och AI-komponenter.
* **Java:** ansvarar för applikationens backend och frontend, implementering av affärslogik, stateful API och endpoints enligt API-kontrakt, integrationer med Azure-tjänster (SQL Database, Blob Storage, Key Vault, Service Bus, OpenAI och Exchange Online), hantering av autentisering och token-baserad auktorisering via Entra ID, säker databasåtkomst, fil- och mediabehandling, loggning och spårbarhet (`request-id` och `user-id`), robust felhantering, retry-/timeout-logik, optimering för samtidiga användare och hög belastning, samt utnyttjande av CI/CD-pipelines för automatiserad build, test och deployment.
* **CDN:** App Service kan hantera initial trafik och videofiler; CDN kan läggas till i nästa fas om belastning ökar
* **Beroenden:** korrekt integration mellan Java och Azure-tjänster är kritisk

👉 Tydlig ansvarsfördelning minskar risk och möjliggör snabbare utveckling av MVP  
👉 Infrastruktur och API är nu tydligt kopplade till systemets funktioner och krav