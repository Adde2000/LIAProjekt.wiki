# Infrastrukturanalys

Här är en strukturerad utvärdering av **Azure vs AWS**, vilka tjänster som behövs för projektet, samt en rimlig **kostnadsuppskattning för MVP-drift** baserat på beskrivningen.

---

# Azure vs AWS

## Microsoft Azure

**Styrkor:**

* Stark integration med Microsoft Entra ID, Microsoft 365, Microsoft Teams och SharePoint
* Enklare identitetshantering (SSO) eftersom vi använder Microsoft
* Bra för företag som vill ha “allt i ett ekosystem”

**Svagheter:**

* Kan bli dyrare vid skalning
* Mindre flexibelt än Amazon Web Services i vissa avancerade scenarier

---

## Amazon Web Services

**Styrkor:**

* Störst utbud av tjänster och flexibilitet
* Ofta billigare på ren infrastruktur
* Väldigt starkt inom CDN/video (via Amazon CloudFront)

**Svagheter:**

* Kräver fler integrationer (t.ex. extern SSO som Entra eller Auth0)
* Ingen naturlig koppling till Microsoft 365

---

## 🧠 Rekommendation (baserat på vår setup)

Eftersom vi använder:

* Entra ID
* Exchange Online
* Teams + SharePoint

👉 **Azure är det mest naturliga valet** (lägre komplexitet, snabbare MVP)

---

# 🧩 Nödvändiga tjänster (Azure-fokus)

Här är en konkret arkitektur:

## 🖥 Hosting (backend + frontend)

* Azure App Service (App Service Plan: **S1** – dedikerad server, ca 1 vCPU, 1.75 GB RAM, ~150–300 kr/mån)
* Alternativ: Azure Kubernetes Service eller Azure Container Apps

👉 MVP: **Azure App Service (S1-plan, enkel att använda, dedikerad server, med autoskalning och inbyggd backup av app-kod, realistiskt ~150–300 kr/mån)**

---

## 🗄 Databas

* Azure SQL Database
  eller
* Azure Cosmos DB

👉 MVP: **Azure SQL (billig + enkel)**

---

## 🔐 SSO / Identitet

* Microsoft Entra ID
  👉 Redan löst via 365-licens

* Managed Identity
  👉 används för säker autentisering mot Azure-tjänster (Azure App Service, Service Bus, SQL Database, Key Vault, Blob Storage) utan hårdkodade credentials

---

## 📧 E-post

Absolut! Här är en uppdaterad version av sektionen **📧 E-post** med **Azure Service Bus** inkluderad:

---

## 📧 E-post

* **Exchange Online**
  👉 Redan löst via 365-licens.

* **Azure Service Bus**
  👉 Används för asynkrona e-postutskick och meddelandehantering. Applikationen skickar meddelanden till en kö, och Service Bus levererar dem till Exchange Online. Detta minskar risken för meddelanden att inte levereras och gör e-posthanteringen mer skalbar och robust.

---

## 🤖 AI (textgenerering, chatbot, automation)

* Azure OpenAI

👉 MVP: **Azure OpenAI (pay-as-you-go, realistiskt ~50–150 kr/mån beroende på usage).**  

**Notering:** Kostnaden är uppskattad för MVP med begränsad användning. Den kan öka med fler frågor eller om vi byter till en kraftfullare modell. För MVP räcker detta som budget, och vi kan justera när vi har faktiska användningsdata.

---

## 🌐 Nätverk & säkerhet

* Azure Virtual Network
* DDoS Protection (gratisnivå som ingår i VNet räcker för MVP)
* Azure Web Application Firewall

---

## 📊 Övervakning

* Azure Monitor
* Application Insights (ingår i Azure Monitor)

---

## 🔄 CI/CD (Continuous Integration / Continuous Deployment)

* **Tjänst:** Azure DevOps Pipelines
* **Syfte:** Automatiserad bygg, test och deployment av backend, frontend och AI-komponenter till dev-miljön
* **MVP-status:** Pay-as-you-go / ingår i Azure DevOps gratisnivå → ingen initial kostnad

👉 MVP: **säkerställer att utvecklings- och testmiljö alltid är uppdaterad, utan extra kostnad initialt**

---

## 🤝 Samarbete

* Microsoft Teams
* SharePoint

---

# 💰 Kostnadsuppskattning (MVP / månad)

## 🧾 Azure MVP – ca:

| Tjänst            | Kostnad/mån     |
| ----------------- | --------------- |
| Azure App Service | ~150–300 kr/mån |
| Azure SQL         | 131,83 kr       |
| Azure Monitor     | 4,51 kr         |
| Virtual Network   | 36,12 kr        |
| Azure OpenAI      | 50 – 150 kr     |

👉 **Totalt: 342 – 622 kr/mån**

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

* Hosting: App Service (S1)
* Databas: Azure SQL
* SSO: Entra ID
* Email: Exchange Online
* AI: Azure OpenAI
* Monitor: Azure Monitor
* Nätverk/säkerhet: Virtual Network + DDoS (gratisnivå)
* CI/CD: Azure DevOps Pipelines
* Samarbete: Teams + SharePoint

**Notering om Front Door/CDN:**

* **Front Door/CDN behövs inte för MVP**, eftersom trafiken initialt är begränsad och App Service kan hantera både backend och videofiler.
* Kan läggas till **i nästa fas** om trafik, videostorlek eller global distribution ökar.

👉 **Budget:** ~342 – 622 kr/mån realistiskt startläge

# Frågor / Svar – drift och serverkonfiguration

Ja, vi har tänkt på serverkonfigurationen, men för MVP hanteras det mesta av Azure som PaaS-lösningar, vilket betyder att traditionell serveradministration inte behövs.

I praktiken innebär det:

* **App Service:** Hanterar OS, TLS/HTTPS, routing och autoskalning, samt har inbyggd backup för återställning av app-kod. MOV ansvarar för att övervaka prestanda (CPU, minne, responstider), loggar och vid behov initiera återställningar.
* **Databas (Azure SQL):** Backup, patchning och drift sköts av Azure. MOV övervakar prestanda, lagring och åtkomstkontroller.
* **Managed Identity:** Applikationen autentiserar sig mot SQL, Key Vault och Service Bus utan hårdkodade credentials. MOV säkerställer att identiteter har korrekt roll och rätt åtkomst.
* **Asynkrona e-postutskick (Service Bus):** E-post skickas via en kö. MOV övervakar köstatus över meddelanden som inte lyckats levereras men behöver inte hantera själva utskicket.
* **CI/CD:** Deployment sker automatiskt via **Azure DevOps Pipelines** eller **GitHub Actions**. MOV kontrollerar pipeline-loggar och eventuella fel.
* **Nätverk & säkerhet:** MOV ansvarar för **Virtual Network och Web Application Firewall (WAF)**, medan grundläggande skydd och DDoS hanteras av Azure.
* **Övervakning:** MOV använder Azure Monitor och Application Insights för att övervaka app, databaser, nätverk och Service Bus-köer.

**Sammanfattning:** MOV:s roll är att övervaka, administrera åtkomst, hantera loggar, köer och pipelines samt säkerställa att tjänster fungerar, medan själva serverdriften, patchning, autoskalning och grundläggande konfiguration sköts automatiskt av Azure. Backup och återställning hanteras av PaaS-tjänsterna, men MOV kan agera vid incidenter.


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
* Infrastructure as Code: Använd Terraform för reproducerbarhet och framtida skalning.
* Managed Identity: Används mot SQL, Key Vault och Service Bus.
* Azure Service Bus: Hanterar asynkrona e-postutskick och gör drift enklare och robust.
* Azure Container Registry: Inte relevant för MVP, deploy sker via Azure DevOps/GitHub Actions.