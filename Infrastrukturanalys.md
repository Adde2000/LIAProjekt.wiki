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

* Azure App Service eller Azure Container Apps
* Alternativ: Azure Kubernetes Service (överdrivet för MVP)

👉 MVP: **Azure Container Apps (pay-as-you-go, ingen fast kostnad, realistiskt ~0–50 kr/mån)**

---

## 🗄 Databas

* Azure SQL Database
  eller
* Azure Cosmos DB

👉 MVP: **Azure SQL (billig + enkel)**

---

## 🎥 CDN (video + statiskt innehåll)

* Azure CDN
  eller
* Azure Front Door

👉 MVP: **Azure Front Door** eftersom **Azure CDN** är påväg att avsättas

---

## 🔐 SSO / Identitet

* Microsoft Entra ID
  👉 Redan löst via 365-licens

---

## 📧 E-post

* Exchange Online
  👉 Redan löst via 365-licens

---

## 🤖 AI (textgenerering, chatbot, automation)

* Azure OpenAI

👉 MVP: **Azure OpenAI (pay-as-you-go, realistiskt ~50–150 kr/mån beroende på usage)**

---

## 🌐 Nätverk & säkerhet

* Azure Virtual Network
* Azure Web Appllication Firewall (ingår i Azure Front Door)
* Azure DDoS Protection

---

## 📊 Övervakning

* Azure Monitor
* Application Insights (ingår i Azure Monitor)

---

## 💾 Backup

* Azure Backup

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

| Tjänst                | Kostnad/mån                  |
| --------------------- | ---------------------------- |
| Azure Container Apps  | Pay-as-you-go (~0–50 kr/mån) |
| Azure SQL             | 131,83 kr                    |
| Azure Front Door      | 53,28 kr                     |
| Azure Monitor         | 4,51 kr                      |
| Azure Backup          | 108,36 kr                    |
| Azure DDoS Protection | 59,08 kr                     |
| Virtual Network       | 36,12 kr                     |
| Azure OpenAI          | 50 – 150 kr                  |

👉 **Totalt: 443 – 593 kr / månad**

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

* Hosting: Container Apps
* Databas: Azure SQL
* CDN: Front Door
* SSO: Entra ID
* Email: Exchange Online
* AI: Azure OpenAI
* Monitor: Azure Monitor
* Backup: Azure Backup
* CI/CD: Azure DevOps Pipelines
* Samarbete: Teams + SharePoint

👉 **Budget:** ~443 – 593 kr/mån realistiskt startläge