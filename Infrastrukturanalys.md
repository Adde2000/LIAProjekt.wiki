# Infrastrukturanalys

Här är en strukturerad utvärdering av **Azure vs AWS**, vilka tjänster som behövs för projektet, samt en rimlig **kostnadsuppskattning för MVP-drift** baserat på beskrivningen.

---

# Azure vs AWS

## Azure

**Styrkor:**

* Stark integration med Microsoft Entra ID, Microsoft 365, Microsoft Teams och SharePoint
* Enklare identitetshantering (SSO) eftersom vi använder Microsoft
* Bra för företag som vill ha “allt i ett ekosystem”
* Stort utbud av PaaS-tjänster (App Service, Logic Apps, Functions) som minskar behovet av serveradministration
* Bra support för hybridmoln och on-prem-lösningar (Azure Stack)
* Global närvaro med många datacenter och compliance-certifieringar

**Svagheter:**

* Kan bli dyrare vid skalning, särskilt om man använder många premiumtjänster
* Mindre flexibelt än AWS i vissa avancerade scenarier och specialiserade tjänster
* Vissa tredjepartsverktyg och open source-tjänster kan ha mindre stöd än på AWS
* Dokumentation kan vara mindre detaljerad för vissa avancerade integrationsscenarion

**Exempel på när Azure är bäst:**

* Företag som redan kör Microsoft 365 och vill minimera integrationsarbete
* Snabb utveckling av MVPs med PaaS-tjänster
* Hybridlösningar där delar ligger on-prem

---

## Amazon Web Services

**Styrkor:**

* Störst utbud av tjänster och flexibilitet, täcker allt från enkel hosting till avancerad AI, Big Data och IoT
* Ofta billigare på ren infrastruktur (IaaS) jämfört med Azure
* Väldigt starkt inom CDN/video (via Amazon CloudFront) och global distribution
* Mycket moget ekosystem för DevOps, automation och CI/CD
* Bra för stora datadrivna applikationer och skalning i massiv skala

**Svagheter:**

* Kräver fler integrationer (t.ex. extern SSO som Entra eller Auth0)
* Ingen naturlig koppling till Microsoft 365, vilket kan göra identitet och dokumentdelning mer komplex
* Stort antal tjänster kan göra plattformen komplex att överblicka
* Kostnadsstruktur kan vara svår att förutsäga vid många små tjänster

**Exempel på när AWS är bäst:**

* Projekt som kräver avancerad skalning, AI, eller omfattande CDN/video
* Företag som prioriterar flexibilitet och låga infrastrukturkostnader
* Organisationer med DevOps-kompetens och behov av specialiserade tjänster
---

## 🧠 Rekommendation (baserat på vår setup)

Eftersom vi använder:

* Entra ID
* Exchange Online
* Teams + SharePoint

👉 **Azure är det mest naturliga valet** (lägre komplexitet, snabbare MVP)

---

# 🧩 Nödvändiga tjänster (Azure-fokus)

## 🖥 Azure App Service (hosting backend + frontend)

* **Beskrivning:** PaaS-tjänst för att köra webbappar och API:er. Hanterar OS, TLS/HTTPS, autoskalning och backup.
* **MVP-användning:** S1-plan (1 vCPU, 1.75 GB RAM)
* **Kostnad:** 150 – 300 kr/mån

---

## 🗄 Azure SQL Database (relationsdatabas för applikationens data)

* **Beskrivning:** Hanterad relationsdatabas för app-data. Backup, patchning och prestanda sköts av Azure.
* **MVP-användning:** Basic
* **Kostnad:** 132 kr/mån

---

## Microsoft Entra ID (SSO och identitetshantering)

* **Beskrivning:** Hanterar användare, grupper, SSO, och rollbaserad åtkomst (RBAC) i applikationen.
* **MVP-användning:** Ingår via Microsoft 365
* **Kostnad:** Ingår i licens

---

## Managed Identity (säker autentisering mellan tjänster utan hårdkodade credentials)

* **Beskrivning:** Säker autentisering mellan app och andra Azure-tjänster utan hårdkodade credentials.
* **MVP-användning:** För App Service att ansluta till SQL, Key Vault, Service Bus
* **Kostnad:** Ingår

---

## Azure Key Vault (hantering av hemligheter och API-nycklar)

* **Beskrivning:** Lagrar och skyddar API-nycklar, lösenord och andra hemligheter. Kan kryptera känslig data.
* **MVP-användning:** Standard, liten usage
* **Kostnad:** 10 – 30 kr/mån

---

## 📧 Exchange Online & Azure Service Bus (e-posthantering och asynkrona meddelandeflöden)

* **Exchange Online**

  * Hanterar traditionell e-post, kalender och kontakter
  * **MVP-användning:** Ingår via 365-licens
  * **Kostnad:** Ingår

* **Azure Service Bus**

  * Hanterar asynkrona e-postutskick och andra meddelandeflöden
  * Skapar köer för retry och fail-safe
  * **MVP-användning:** Basic / liten usage
  * **Kostnad:** 20 – 50 kr/mån

---

## 🌐 Azure API Management (API-exponering och säkerhet)

* **Beskrivning:** Exponerar backend-API:er, hanterar säkerhet, rate-limiting och logging av API-trafik.
* **MVP-användning:** Developer SKU
* **Kostnad:** 30 – 60 kr/mån

---

## 📦 Azure Blob Storage (filer och video)

* **Beskrivning:** Lagring av filer, dokument och video med möjlighet till direktåtkomst från App Service eller CDN.
* **MVP-användning:** 10–50 GB
* **Kostnad:** 10 – 50 kr/mån

---

## 🤖 Azure OpenAI (AI / textgenerering / chatbot)

* **Beskrivning:** AI-tjänst för textgenerering, chatbot och automation.
* **MVP-användning:** Begränsad användning, pay-as-you-go
* **Kostnad:** 50 – 150 kr/mån

---

## 🌐 Nätverk & säkerhet

* **Azure Virtual Network + DDoS Protection (basnivå)**

  * Isolerar och skyddar trafik
  * **Kostnad:** 36 kr/mån

* **Web Application Firewall (WAF)**

  * Skyddar mot vanliga webbattacker
  * **MVP-användning:** Liten SKU
  * **Kostnad:** Ingår

---

## 📊 Övervakning

* **Azure Monitor + Application Insights**

  * Samlar loggar, metrics och larm för app, databaser, Service Bus och nätverk
  * **MVP-användning:** Basic / liten usage
  * **Kostnad:** 5 – 10 kr/mån

---

## 🔄 Azure DevOps Pipelines (CI/CD)

* **Beskrivning:** Automatiserad bygg, test och deployment av backend, frontend och AI-komponenter.
* **MVP-användning:** Gratisnivå räcker
* **Kostnad:** Ingår

---

## 🤝 Samarbete

* **Microsoft Teams + SharePoint**

  * Kommunikation och dokumentdelning
  * **MVP-användning:** Ingår via 365-licens
  * **Kostnad:** Ingår

---

# 💰 MVP Kostnadstabell – Azure

| Tjänst / Funktion                        | Beskrivning / MVP-användning                | Kostnad/mån (ca) |
| ---------------------------------------- | ------------------------------------------- | ---------------- |
| **Azure App Service**                    | Hosting backend + frontend, autoskalning    | 150 – 300 kr     |
| **Azure SQL Database**                   | Relationsdatabas, hanterad                  | 132 kr           |
| **Microsoft Entra ID**                   | SSO och identitetshantering, via 365        | Ingår            |
| **Managed Identity**                     | Säker app-till-tjänst autentisering         | Ingår            |
| **Azure Key Vault**                      | Lagring av hemligheter och API-nycklar      | 10 – 30 kr       |
| **Exchange Online**                      | Traditionell e-post, kalender och kontakter | Ingår            |
| **Azure Service Bus**                    | Asynkrona e-postutskick och köhantering     | 20 – 50 kr       |
| **Azure API Management**                 | API-exponering, säkerhet och logging        | 30 – 60 kr       |
| **Azure Blob Storage**                   | Lagring av filer och video                  | 10 – 50 kr       |
| **Azure OpenAI**                         | Textgenerering, AI-komponenter              | 50 – 150 kr      |
| **Azure Monitor + Application Insights** | Loggar, metrics och larm                    | 5 – 10 kr        |
| **Azure Virtual Network + DDoS**         | Nätverksskydd, isolering                    | 36 kr            |
| **Web Application Firewall (WAF)**       | Skydd mot webbattacker                      | Ingår            |

**Totalt:** 443 – 838 kr/mån ✅

---

## 🧾 AWS motsvarighet (för jämförelse)

| Funktion | AWS-tjänst                         |
| -------- | ---------------------------------- |
| Hosting  | AWS Elastic Beanstalk / Amazon EC2 |
| Databas  | Amazon RDS                         |
| CDN      | Amazon CloudFront                  |
| SSO      | AWS IAM Identity Center            |

👉 Kostnad: **~100 – 400 kr / månad** (lite billigare men mer komplex setup)

---

# 🧠 Slutsats

## ✅ Välj Azure om:

* Ni kör Microsoft 365 (vi gör det)
* Ni vill bygga snabbt MVP
* Ni vill minimera integrationsarbete

## ✅ Välj AWS om:

* Ni prioriterar lägsta möjliga infra-kostnad
* Ni har DevOps-kompetens
* Ni planerar avancerad skalning/video

---

# 🚀 Rekommenderad MVP-setup

* Hosting: App Service
* Databas: Azure SQL Database
* SSO: Entra ID
* Säker autentisering med: Managed Identity
* Hantering av hemligheter och API-nycklar via: Azure Key Vault
* API-exponering och säkerhet: Azure API Management
* Filer och video: Azure Blob Storage
* E-post: Exchange Online tillsammans med Azure Service Bus
* AI: Azure OpenAI
* Övervakning: Azure Monitor & Application Insights
* Nätverk & Säkerhet: Virtual Network, WAF + DDoS (gratisnivå)
* CI/CD: Azure DevOps Pipelines
* Samarbete: Teams + SharePoint

**Notering om Front Door/CDN:**

* **Front Door/CDN behövs inte för MVP**, eftersom trafiken initialt är begränsad och App Service kan hantera både backend och videofiler.
* Kan läggas till **i nästa fas** om trafik, videostorlek eller global distribution ökar.

# Frågor / Svar – drift och serverkonfiguration

Ja, vi har tänkt på serverkonfigurationen, men för MVP hanteras det mesta av Azure som PaaS-lösningar, vilket innebär att traditionell serveradministration inte behövs.

I praktiken ser det ut så här:

* **App Service** tar hand om operativsystem, TLS/HTTPS, routing och autoskalning. Den har även inbyggd backup för återställning av app-kod. MOV ansvarar för att övervaka prestanda (CPU, minne, responstider), loggar och att vid behov initiera återställningar.
* **Databasen (Azure SQL)** hanteras av Azure vad gäller backup, patchning och drift. MOV övervakar prestanda, lagring och åtkomstkontroller.
* **Managed Identity** gör att applikationen kan autentisera sig mot SQL, Key Vault och Service Bus utan hårdkodade credentials. MOV säkerställer att identiteter har rätt roller och behörigheter.
* **Entra ID** hanterar användarautentisering och applikationsbehörigheter. MOV ansvarar för att konfigurera roller, grupper och säkerhetsprinciper samt övervaka autentiseringsproblem.
* **Azure Key Vault** används för säker lagring av hemligheter och API-nycklar. MOV konfigurerar åtkomstpolicyer, övervakar åtkomst och säkerställer att känslig information hanteras korrekt.
* **API-exponering och säkerhet (Azure API Management)** används för att publicera, skydda och övervaka API:er. MOV konfigurerar åtkomstkontroller, policyer, rate limiting och övervakar användning och säkerhet.
* **Filer och video (Azure Blob Storage)** används för lagring och åtkomst av stora filer och media. MOV övervakar lagring, åtkomstkontroller och säkerställer att data hanteras på ett säkert sätt.
* **E-post och meddelandehantering (Exchange Online + Azure Service Bus)** gör att e-post och asynkrona meddelanden hanteras på ett pålitligt sätt. MOV övervakar köstatus, meddelanden som inte lyckats att levereras och leveransproblem, men hanterar inte själva utskicket.
* **AI (Azure OpenAI)** används för att köra AI-modeller och intelligenta funktioner i applikationen. MOV ansvarar för att övervaka användning, åtkomstkontroller och säkerställa att AI-tjänster integreras på ett säkert sätt.
* **Samarbete (Teams + SharePoint)** används för intern kommunikation, dokumenthantering och samarbetsflöden. MOV övervakar åtkomst, behörigheter och säkerställer att data delas på ett korrekt och säkert sätt.
* **CI/CD via Azure DevOps Pipelines** gör deployment automatiskt. MOV kontrollerar pipeline-loggar och hanterar eventuella fel.
* **Nätverk och säkerhet** täcks av MOV genom Virtual Network och Web Application Firewall (WAF), medan grundläggande skydd och DDoS hanteras av Azure.
* **Övervakning** sker med Azure Monitor och Application Insights, där MOV övervakar applikation, databaser, nätverk och Service Bus-köer.

**Sammanfattning:** MOV:s roll handlar om övervakning, åtkomstadministration, logghantering, köer och pipelines samt att säkerställa att tjänster fungerar. Själva serverdriften, patchning, autoskalning och grundläggande konfiguration sköts automatiskt av Azure, och backup/återställning hanteras av PaaS-tjänsterna, men MOV kan ingripa vid incidenter.


## 1. Reverse Proxy (Traefik/Nginx)

Eftersom vi använder **Azure App Service** behövs inte en separat reverse proxy i MVP. App Service tar hand om:

* HTTPS och TLS-terminering
* Routing till rätt applikation
* Hantering av headers

En reverse proxy kan bli aktuell i framtiden om vi vill köra flera containerbaserade tjänster bakom samma domän, men för MVP räcker App Service.

---

## 2. Infrastructure as Code (Terraform)

Det är starkt rekommenderat att använda **Terraform** för Infrastructure as Code, även för MVP. Med Terraform kan vi skapa och återställa miljön på ett reproducerbart sätt. Exempel på vad som kan definieras:

* App Service-plan och inställningar
* Azure SQL-databas
* Virtual Network
* Managed Identity
* Service Bus och relaterade funktioner

För MVP börjar vi initialt deploya allt manuellt via portalen, men Terraform gör framtida skalning och ändringar mycket enklare och säkrare. Detta är något vi planerar att införa i framtiden för att snabbt kunna återskapa och uppdatera hela miljön vid behov.

---

## 3. Managed Identity

App Service kan använda Managed Identity för att:

* Autentisera mot Azure SQL Database
* Autentisera mot Azure Key Vault
* Autentisera mot Service Bus (för asynkrona e-postutskick)

Det innebär att inga credentials behöver hårdkodas i koden.

---

## 4. Asynkrona e-postutskick (Azure Service Bus)

E-postjobben läggs i en kö istället för att skickas direkt från API-anropet. Ett separat **konsumentprogram** tar hand om att skicka mailen i bakgrunden – i vårt fall är detta **Java-applikationen** som körs i App Service.

* Om ett mail inte lyckas att levereras påverkar det inte användarupplevelsen.
* Driftavdelningen (MOV) ansvarar för övervakning av både Service Bus-kön och konsumentprogrammet, inklusive CPU, minne, loggar och eventuella fel, utan att behöva ändra applikationen.

För MVP är det tekniskt möjligt att skicka mail direkt från API:t genom Exchange Online, men att använda Service Bus med ett konsumentprogram gör lösningen mer robust och minskar driftpåverkan redan från start.

---

## 5. Azure Container Registry

Eftersom vi valde att köra App Service istället för containerbaserade tjänster som Azure Container Apps behövs Azure Container Registry inte för MVP. App Service kan deploya direkt från Azure DevOps eller GitHub Actions.

---

## 6. AI-leverantör och GDPR

**Fråga:** Har ni diskuterat valet av AI-leverantör ur ett dataperspektiv? Data som skickas till OpenAI (USA-baserat) lyder under amerikansk lagstiftning, vilket kan ställas mot GDPR och var er kunds data faktiskt får lagras och behandlas. Det är värt att titta på alternativen: [Mistral AI](https://mistral.ai) är franskt, EU-baserat och erbjuder modeller via API, eller om ni vill hålla allt inom er egen infrastruktur finns [Ollama](https://ollama.com) för lokal körning. Vilket alternativ som passar bäst beror på krav, budget och ambitionsnivå — men frågan bör ställas medvetet, inte besvaras av en standardinställning.  

**Svar:** För MVP använder vi **Azure OpenAI**, vilket ger enkel integration, pay-as-you-go och stöd för stateful API:er. Vi säkerställer att endast anonymiserad eller icke-känslig data skickas till AI-tjänsten, vilket minimerar GDPR-risker. För produktion behöver vi fortsatt utvärdera datalagring och säkerhet, men Azure erbjuder även möjligheter till regional datalagring inom EU för att möta GDPR-krav.

---

## 7. GDPR och regionval

**Fråga:** Allt ligger i East US / East US 2. Hur ser det ut ur ett GDPR-perspektiv när det gäller en svensk kund och lagring av personuppgifter?  

**Svar:** Vi har ännu inte skapat de Azure-tjänster och resurser som behövs, och därför har vi inte valt region än. När vi sätter upp allt kommer vi **välja EU-regioner** (t.ex. North Europe eller West Europe) för att säkerställa att svensk kunddata hanteras inom EU och uppfyller GDPR-krav.

---

### Sammanfattning för serverkonfigurationen

* Reverse Proxy: Inte nödvändig för MVP, App Service hanterar routing och TLS.
* Infrastructure as Code: Använd Terraform senare för reproducerbarhet och framtida skalning.
* Managed Identity: Används mot SQL, Key Vault och Service Bus.
* Azure Service Bus: Hanterar asynkrona e-postutskick och gör drift enklare och robust.
* Azure Container Registry: Inte relevant för MVP, deploy sker via Azure DevOps Pipeline.