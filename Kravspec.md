## Beskriv väsentliga detaljer som projektet ska innehålla:

### Koncept

Lärportal med integration till AI-chattbot

### Målsättning

Skapa en Lärportal med bra användarvänlighet så att alla kan använda den intuitivt.

### Tydlig målgrupp

Kursansvariga och kursdeltagare med okänd teknisk kompetens

### Tidsplan

Se veckoplan i ***Högsbo Säljkonsult AB.docx***

### Säkerhetskrav

Entra ID används för autentisering, HTTPS

## Skriv korta användarberättelser/user stories

### User Stories

* Användare ska kunna logga in och få tillgång till sin användarroll
* Kursansvarig kan ladda upp material och tester
* Kursansvarig ska kunna ladda upp video som deltagare kan se.
* Deltagare kan komma åt material för en del, och utföra test på den delen
* Deltagare kommer inte åt nästa del utan klarat test på tidigare del
* När deltagare klarar en del så ökas en progressindikator procentuellt till hur många delar det finns.
* E-postnotifieringar vid registrering, avklarat test och slutförd kurs
* Admin kan CRUD för AI-personas
* Deltagare ska kunna ställa frågor till en/flera AI-persona kopplade till kursen

## Beskriv alla väsentliga funktioner utifrån företagets behov

Gallra och prioritera bland önskade funktioner.
Funktionalitet ökar komplexiteten i applikationen eller hemsidan, är ofta tidskrävande vilket gör projektet dyrare.
Jag rekommenderar att man utvecklar de högst prioriterade funktionerna i första versionen och lägger till fler funktioner efter hand i kommande versioner.

### Grundfunktioner

* Inloggning med roller: administratör, kursansvarig och kursdeltagare
* Kursadministration: skapa och redigera kurser, avsnitt och material
* Stöd för textbaserat material och inbäddade videofilmer
* Test efter varje avsnitt – deltagaren måste klara testet före upplåsning av nästa avsnitt
* Progressionsspårning per deltagare och kurs
* E-postnotifieringar vid registrering, avklarat test och slutförd kurs

### AI-funktioner

* Chattgränssnitt där deltagaren kan ställa frågor till fiktiva AI-drivna karaktärer kopplade till respektive kurs
* Karaktärerna svarar kontextuellt baserat på kursens innehåll via **Azure OpenAI**
* Valfri utvidgning: röstinmatning (speech-to-text) och talsvar (text-to-speech) för tillgängligare interaktion
* Promptdesign för att styra karaktärernas personlighet, kunskapsområde och gränser

## Data och databas

Vilka krav och behov finns det?
Kommer information/data att samlas in och lagras i en databas?
Ska det skickas ut automatiska meddelanden? Ska databasen kopplas mot externa system?

Systemet kommer att samla in och lagra information om användare, kurser, kursmaterial, tester, progression samt notifieringar och kommunikation mellan användare och AI-funktioner.
Denna information lagras i **Azure SQL Database** för att säkerställa att data hanteras strukturerat, säkert och tillförlitligt.

Databasen ska stödja hantering och uppdatering av information, exempelvis vid registrering av deltagare, registrering av testresultat och uppföljning av progression i kurser.
Systemet ska även kunna generera automatiska meddelanden, såsom e-postnotifieringar vid registrering, avklarat test eller slutförd kurs, baserat på händelser som registreras i databasen.

Systemet kan komma att kopplas till externa tjänster, exempelvis för e-postutskick eller AI-funktionalitet via externa API.
En **Azure SQL Database** väljs som databaslösning eftersom den lämpar sig väl för ett system med tydliga relationer mellan data och krav på hög dataintegritet och stabilitet.

## Administrationspanel

### Vad ska kunna administreras på hemsidan/i appen?

Skapa, redigera och ta bort kursmaterial och koppla AI-personas med AI-chatt till kurser.

### Ska olika personer ha olika behörighet?

Systemet ska använda extern autentisering via Microsoft Entra ID för att verifiera användarens identitet vid inloggning. Efter lyckad inloggning ska systemet hämta användarens roll och behörigheter från den interna databasen.

Roller ska lagras och hanteras i systemets databas och kopplas till respektive användare. Exempel på roller är administratör, kursansvarig och kursdeltagare. Behörigheter i systemet ska baseras på dessa roller och styra åtkomst till funktioner och innehåll.

Systemet ska möjliggöra att roller kan ändras och administreras via systemets administrationsfunktioner utan att ändringar behöver göras i det externa autentiseringssystemet.

### Finns det önskemål kring användardokumentation och utbildning i administrationspanelen?

## Gemensam kravspecifikation

Skriv gemensam kravspec med moln-studenterna.

* Definiera API-kontrakt: autentiseringsflöde, dataformat, endpoints.
* Planera spårbarhet - hur kopplas krav till testfall?

### Dataformat

Lagras som markdown filer (ai-personas)

### Projektets struktur
**Lagerarkitektur** (`controller → service → repository`)

### Autentiseringsflöde

Systemet ska använda extern autentisering via Microsoft Entra ID för att verifiera användarens identitet vid inloggning. Efter lyckad inloggning ska systemet hämta användarens roll och behörigheter från den interna databasen.

Roller ska lagras och hanteras i systemets databas och kopplas till respektive användare. Exempel på roller är administratör, kursansvarig och kursdeltagare. Behörigheter i systemet ska baseras på dessa roller och styra åtkomst till funktioner och innehåll.

Systemet ska möjliggöra att roller kan ändras och administreras via systemets administrationsfunktioner utan att ändringar behöver göras i det externa autentiseringssystemet.


### Endpoints

* /
* /user
* /course
* /course/section
* /course/section/test
* /aicharacters
* /aiconversation - stateful API för chattbot
* /login - ??? kommer man via redirect direkt till entra id login eller ska man ha access utan auth för att kunna logga in här?

### Infrastrukturkrav

### SLA / Tillgänglighet

Systemet ska vara stabilt och tillgängligt enligt SLA. API-svarstider ska vara snabba och felhantering robust. Driftstörningar ska loggas och generera larm.

* Drift ska ske via **Azure App Services** och **Azure SQL Database**.
* Övervakning ska ske via **Azure Monitor & Application Insights** och omfatta CPU, minne, lagring, nätverk och tjänstefel.
* Incidenter ska larma relevant operativ personal.
* Systemets drift och prestanda ska övervakas kontinuerligt, inklusive App Service-instanser, SQL-databas och Blob Storage.
* **MOV-teamets ansvar:** övervaka loggar, köer, pipelines och incidenter, men inte traditionell serverdrift. App Service och SQL Database hanterar OS, patchning, TLS/HTTPS, autoskalning och backup automatiskt.

### Skalning

Autoskalning ska konfigureras för att hantera hög och varierande belastning, inklusive:

* AI-chatt
* Videoinnehåll (lagras i Blob Storage)
* Många samtidiga användare under tester

**Azure App Services och Azure SQL Database ska stödja horisontell skalning.**  
Rate limting ska användas på API och AI-anrop för att skydda mot överbelastning och kostnadsökningar.

### Backup / Restore

* Databaser i Azure SQL Database ska skyddas med inbyggda säkerhetskopior, medan App Service-instanser och tillhörande filer säkerhetskopieras regelbundet via App Services inbyggda backupfunktion och kan lagras krypterat i Azure Blob Storage för redundans.
* Restore ska kunna utföras snabbt vid behov.
* Backupdata och filer i Blob Storage ska lagras krypterat och säkert.

### Säkerhet

* SSO och MFA via **Entra ID** är obligatoriskt.
* Conditional Access ska användas för betrodda regioner och för att blockera riskinloggningar.
* Nätverkssäkerhet ska implementeras med **WAF** (Web Application Firewall) och **private endpoints**.
* All kommunikation ska ske via HTTPS (TLS 1.2+).
* API:er ska använda **OAuth2 / OpenID Connect** och token-baserad autentisering.
* Rate limiting och throttling ska konfigureras för att skydda mot överbelastning.
* Alla API-anrop ska inkludera `request-id` och `user-id`.
* Hemligheter (API-nycklar) ska lagras i Azure Key Vault.

### Loggning & spårbarhet

* Central logghantering via **Application Insights**.
* Loggar ska omfatta:

  * API-anrop (endpoint, statuskod, svarstid)
  * Användarhändelser (CRUD, testresultat, AI-interaktion)
  * `request-id` och `user-id`
* Audit-loggar för administrativa ändringar, inklusive AI-personas.
* Larmnivåer och notifieringar för incidenter ska definieras.

### AI-integration

* AI-tjänster ska hanteras via **Azure OpenAI**.
* API-nycklar ska lagras i **Azure Key Vault**.
* API:er ska vara **stateful** för att kunna komma ihåg tidigare historik mellan anrop.
* Loggning får inte innehålla känslig användardata.
* Möjlighet till text-to-speech / speech-to-text ska kunna läggas till i framtiden.
* Promptdesign och persona-konfigurationer ska kunna hanteras via administrationspanelen.
* Systemet ska hantera prompt-hantering och kontext kopplad till kursinnehåll.
* Stateful chat-logik ska integreras med /aiconversation endpoint för att säkerställa korrekt AI-svar baserat på tidigare interaktioner.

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
---

## Exchange Online-konfiguration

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

## Beroenden till Javagruppen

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

### Infrastruktur & molnkomponenter

* **Azure App Service** – Hosting av backend-API och frontend, autoskalning, TLS/HTTPS, backup och integration med Managed Identity.
* **Azure SQL Database** – Relationsdatabas för kurser, användare, testresultat och AI-interaktioner; hanterar backup/restore och skalning.
* **Azure Blob Storage** – Krypterad lagring av filer, kursmaterial och videoinnehåll; stöd för uppladdning/hämtning via API.
* **Azure Service Bus** – Asynkron meddelandehantering, t.ex. köer för e-postutskick och händelseloggar.
* **Azure OpenAI** – AI-chattar och stateful konversationer kopplade till kursinnehåll; loggning utan känslig data.
* **Azure Monitor & Application Insights** – Central loggning och övervakning av API, AI-anrop, prestanda och incidenter.
* **Azure API Management** – Säker API-exponering med autentisering, rate limiting och versionering.
* **Azure Key Vault** – Säker lagring av API-nycklar, certifikat och andra hemligheter; åtkomst via Managed Identity.
* **CI/CD (Azure DevOps Pipelines)** – Automatiserad bygg, test och deployment av applikation och AI-komponenter.