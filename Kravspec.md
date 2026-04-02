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
- Användare ska kunna logga in och få tillgång till sin användarroll
- Kursansvarig kan ladda upp material och tester
- Kursansvarig ska kunna ladda upp video som deltagare kan se.
- Deltagare kan komma åt material för en del, och utföra test på den delen
- Deltagare kommer inte åt nästa del utan klarat test på tidigare del
- När deltagare klarar en del så ökas en progressindikator procentuellt till hur många delar det finns.
- E-postnotifieringar vid registrering, avklarat test och slutförd kurs
- Admin kan CRUD för AI-personas
- Deltagare ska kunna ställa frågor till en/flera AI-persona kopplade till kursen

## Beskriv alla väsentliga funktioner utifrån företagets behov 
Gallra och prioritera bland önskade funktioner.
Funktionalitet ökar komplexiteten i applikationen eller hemsidan, är ofta tidskrävande vilket gör projektet dyrare.
Jag rekommenderar att man utvecklar de högst prioriterade funktionerna i första versionen och lägger till fler funktioner efter hand i kommande versioner.

### Grundfunktioner
- Inloggning med roller: administratör, kursansvarig och kursdeltagare
- Kursadministration: skapa och redigera kurser, avsnitt och material
- Stöd för textbaserat material och inbäddade videofilmer
- Test efter varje avsnitt – deltagaren måste klara testet före upplåsning av nästa avsnitt
- Progressionsspårning per deltagare och kurs
- E-postnotifieringar vid registrering, avklarat test och slutförd kurs

### AI-funktioner
- Chattgränssnitt där deltagaren kan ställa frågor till fiktiva AI-drivna karaktärer kopplade till respektive kurs
- Karaktärerna svarar kontextuellt baserat på kursens innehåll via LLMintegration
  (t.ex. Azure OpenAI eller OpenAI API)
- Valfri utvidgning: röstinmatning(speech-to-text) och talsvar (text- tospeech) för tillgängligare interaktion
- Promptdesign för att styra karaktärernas personlighet, kunskapsområde och gränser


## Data och databas
Vilka krav och behov finns det?
Kommer information/data att samlas in och lagras i en databas?
Ska det skickas ut automatiska meddelanden? Ska databasen kopplas mot externa system?

Systemet kommer att samla in och lagra information om användare, kurser, kursmaterial, tester, progression samt notifieringar och kommunikation mellan användare och AI-funktioner. 
Denna information lagras i en databas för att säkerställa att data hanteras strukturerat, säkert och tillförlitligt sätt.

Databasen ska stödja hantering och uppdatering av information, exempelvis vid registrering av deltagare, registrering av testresultat och uppföljning av progression i kurser, 
Systemet ska även kunna generera automatiska meddelanden, såsom e-postnotifieringar vid registrering, avklarat test eller slutförd kurs, baserat på händelser som registreras i databasen.

Systemet kan komma att kopplas till externa tjänster, exempelvis  för e-postutskick eller AI-funktionalitet via externa API. 
En relationsdatabas, exempelvis PostgreSQL, väljs som databaslösning eftersom den lämpar sig väl för ett system med tydliga relationer mellan data och krav på hög dataintegritet och stabilitet.

## Administrationspanel 

### Vad ska kunna administreras på hemsidan/i appen?
Skapa, redigera och ta bort kursmaterial och koppla AI-personas med AI-chatt till kurser.

### Ska olika personer ha olika behörighet?
Kursdeltagare, kursansvarig och administratör ska ha olika behörigheter

### Finns det önskemål kring användardokumentation och utbildning i administrationspanelen?

## Gemensam kravspecifikation 
Skriv gemensam kravspec med moln-studenterna.
- Definiera API-kontrakt: autentiseringsflöde, dataformat, endpoints.
- Planera spårbarhet - hur kopplas krav till testfall?

### dataformat
markdown, json? (ai-personas)

### autentiseringsflöde
Entra ID

### Endpoints
- /
- /user
- /course
- /course/section
- /course/section/test
- /aicharacters
- /aiconversation - stateful API för chattbot
- /login - ??? kommer man via redirect direkt till entra id login eller ska man ha access utan auth för att kunna logga in här?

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
- Användare ska kunna logga in och få tillgång till sin användarroll
- Kursansvarig kan ladda upp material och tester
- Kursansvarig ska kunna ladda upp video som deltagare kan se.
- Deltagare kan komma åt material för en del, och utföra test på den delen
- Deltagare kommer inte åt nästa del utan klarat test på tidigare del
- När deltagare klarar en del så ökas en progressindikator procentuellt till hur många delar det finns.
- E-postnotifieringar vid registrering, avklarat test och slutförd kurs
- Admin kan CRUD för AI-personas
- Deltagare ska kunna ställa frågor till en/flera AI-persona kopplade till kursen

## Beskriv alla väsentliga funktioner utifrån företagets behov 
Gallra och prioritera bland önskade funktioner.
Funktionalitet ökar komplexiteten i applikationen eller hemsidan, är ofta tidskrävande vilket gör projektet dyrare.
Jag rekommenderar att man utvecklar de högst prioriterade funktionerna i första versionen och lägger till fler funktioner efter hand i kommande versioner.

### Grundfunktioner
- Inloggning med roller: administratör, kursansvarig och kursdeltagare
- Kursadministration: skapa och redigera kurser, avsnitt och material
- Stöd för textbaserat material och inbäddade videofilmer
- Test efter varje avsnitt – deltagaren måste klara testet före upplåsning av nästa avsnitt
- Progressionsspårning per deltagare och kurs
- E-postnotifieringar vid registrering, avklarat test och slutförd kurs

### AI-funktioner
- Chattgränssnitt där deltagaren kan ställa frågor till fiktiva AI-drivna karaktärer kopplade till respektive kurs
- Karaktärerna svarar kontextuellt baserat på kursens innehåll via LLMintegration
  (t.ex. Azure OpenAI eller OpenAI API)
- Valfri utvidgning: röstinmatning(speech-to-text) och talsvar (text- tospeech) för tillgängligare interaktion
- Promptdesign för att styra karaktärernas personlighet, kunskapsområde och gränser


## Data och databas
Vilka krav och behov finns det?
Kommer information/data att samlas in och lagras i en databas?
Ska det skickas ut automatiska meddelanden? Ska databasen kopplas mot externa system?

Systemet kommer att samla in och lagra information om användare, kurser, kursmaterial, tester, progression samt notifieringar och kommunikation mellan användare och AI-funktioner. 
Denna information lagras i en databas för att säkerställa att data hanteras strukturerat, säkert och tillförlitligt sätt.

Databasen ska stödja hantering och uppdatering av information, exempelvis vid registrering av deltagare, registrering av testresultat och uppföljning av progression i kurser, 
Systemet ska även kunna generera automatiska meddelanden, såsom e-postnotifieringar vid registrering, avklarat test eller slutförd kurs, baserat på händelser som registreras i databasen.

Systemet kan komma att kopplas till externa tjänster, exempelvis  för e-postutskick eller AI-funktionalitet via externa API. 
En relationsdatabas, exempelvis PostgreSQL, väljs som databaslösning eftersom den lämpar sig väl för ett system med tydliga relationer mellan data och krav på hög dataintegritet och stabilitet.

## Administrationspanel 

### Vad ska kunna administreras på hemsidan/i appen?
Skapa, redigera och ta bort kursmaterial och koppla AI-personas med AI-chatt till kurser.

### Ska olika personer ha olika behörighet?
Kursdeltagare, kursansvarig och administratör ska ha olika behörigheter

### Finns det önskemål kring användardokumentation och utbildning i administrationspanelen?

## Gemensam kravspecifikation 
Skriv gemensam kravspec med moln-studenterna.
- Definiera API-kontrakt: autentiseringsflöde, dataformat, endpoints.
- Planera spårbarhet - hur kopplas krav till testfall?

### dataformat
markdown, json? (ai-personas)

### autentiseringsflöde
Entra ID

### Endpoints
- /
- /user
- /course
- /course/section
- /course/section/test
- /aicharacters
- /aiconversation - stateful API för chattbot
- /login - ??? kommer man via redirect direkt till entra id login eller ska man ha access utan auth för att kunna logga in här?

Perfekt! Här är din ursprungliga text **oförändrad**, med meningen korrekt placerad under **AI-integration**:

---

## Infrastrukturkrav

### SLA / Tillgänglighet

Systemet ska vara stabilt och tillgängligt enligt avtalad SLA. API-svarstider ska vara snabba och felhantering robust. Driftstörningar ska loggas och generera larm.

* Drift ska ske via **Azure Container Apps** och **Azure SQL Database**.
* Övervakning ska ske via **Azure Monitor & Application Insights** och omfatta CPU, minne, lagring, nätverk och tjänstefel.
* Incidenter ska larma relevant operativ personal.

### Skalning

Autoskalning ska konfigureras för att hantera hög och varierande belastning, inklusive:

* AI-chatt
* Videoinnehåll (lagras i Blob Storage)
* Många samtidiga användare under tester

Azure-tjänster som **Azure Container Apps** och **Azure SQL Database** ska stödja horisontell skalning.

### Backup / Restore

* Databaser ska säkerhetskopieras regelbundet med **Azure Backup**.
* Restore ska kunna utföras snabbt vid behov.
* Backupdata och filer i **Blob Storage** ska lagras krypterat och säkert.

### Säkerhet

* SSO och MFA via **Entra ID** är obligatoriskt.
* Conditional Access ska användas för betrodda regioner och för att blockera riskinloggningar.
* Nätverkssäkerhet ska implementeras med **WAF** (Web Application Firewall) och **private endpoints**.
* All kommunikation ska ske via HTTPS (TLS 1.2+).
* API:er ska använda **OAuth2 / OpenID Connect** och token-baserad autentisering.
* Rate limiting och throttling ska konfigureras för att skydda mot överbelastning.
* Alla API-anrop ska inkludera `request-id` och `user-id`.

### Loggning & spårbarhet

* Central logghantering via **Application Insights**.
* Loggar ska omfatta:

  * API-anrop (endpoint, statuskod, svarstid)
  * Användarhändelser
  * `request-id` och `user-id`
* Loggar ska kunna användas för felsökning, verifiering av krav och uppföljning.
* Audit-loggar ska finnas för administrativa ändringar (t.ex. användare och roller).

### AI-integration

* AI-tjänster ska hanteras via **Azure OpenAI**
* API-nycklar ska lagras i **Azure Key Vault**.
* Rate limiting ska användas för att kontrollera kostnader.
* Loggning ska ske utan att känslig data sparas.
* API:er ska vara **stateful** för att kunna komma ihåg tidigare historik mellan anrop.

### Entra ID-struktur

* **Tenant:** `företag.se`

* **Roller (anpassade efter systemet):**

  * `Admin`
  * `CourseAdmin` (Kursansvarig)
  * `Participant` (Kursdeltagare)
  * `External`

* **Rollbeskrivningar:**

  * **Admin:** Full åtkomst till systemet
  * **CourseAdmin:** Hantera kurser, material och tester
  * **Participant:** Delta i kurser och genomföra tester
  * **External:** Begränsad åtkomst

* **Övrigt:**

  * App registrations för frontend och backend
  * MFA obligatoriskt
  * Roller skickas som claims i token

### Exchange Online-konfiguration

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
  * Rekommenderat: asynkrona utskick (kö-baserat)

* **Säkerhet:**

  * SPF, DKIM och DMARC konfigurerade

### Beroenden till Javagruppen

#### Autentisering

* Azure tillhandahåller Entra ID och app registrations
* Java implementerar OAuth2/OIDC och tokenhantering

#### API

* Azure exponerar API via API Management
* Java implementerar endpoints enligt kravspec

#### Databas

* Azure ansvarar för drift
* Java ansvarar för queries och optimering

#### Storage

* Azure tillhandahåller Blob Storage
* Java hanterar filuppladdning och hämtning

#### Loggning & spårbarhet

* Java skickar loggar (request-id, user-id)
* Azure lagrar och analyserar via Application Insights

#### AI

* Azure tillhandahåller AI-tjänster
* Java hanterar logik och konversation

#### E-post

* Azure tillhandahåller Exchange Online
* Java triggar utskick baserat på händelser