# 📐 Infrastrukturspecifikation

## 🧩 Plattform

* **Azure:** Microsoft Azure (hosting, databas, nätverk)
* **Azure:** Microsoft Entra ID (SSO och identitetshantering)
* **Azure:** Exchange Online (e-posthantering)
* **Azure:** Microsoft Teams + SharePoint (samarbete)
* **Java:** Applikation (API + ev. frontend) samt integrationer

---

## 📊 SLA & tillgänglighet

* **Azure:**

  * Drift via Azure Container Apps och Azure SQL Database

* **Java:**

  * Stabil applikation
  * Snabba API-svarstider
  * Robust felhantering

---

## 📈 Skalning

* **Azure:**

  * Autoskalning via Azure Container Apps

* **Java:**

  * Stateless API (krav för skalning)
  * Effektiv kod utan flaskhalsar

---

## 💾 Backup

* **Azure:**

  * Backup av Azure SQL Database
  * Restore via Azure Backup
  * Säker lagring i Blob Storage

* **Java:**

  * Transaktionshantering
  * Säker dataskrivning

---

## 🛡 Säkerhet

* **Azure:**

  * SSO + MFA via Entra ID
  * Conditional Access (betrodda regioner, blockera riskinloggningar)
  * Nätverkssäkerhet (WAF, private endpoints)
  * Loggning via Azure Monitor & Application Insights

* **Java:**

  * OAuth2 / OpenID Connect
  * Token-validering
  * Auktorisering via roller/claims
  * Inputvalidering och säker kod
  * Rate limiting / skydd mot attacker

---

## 🧱 Entra ID-struktur

* **Tenant:** `företag.se`

* **Grupper (roller):**

  * `Admin`
  * `Editor`
  * `User`
  * `External`

* **Rollbeskrivningar:**

  * **Admin:** Full åtkomst till systemet, hanterar användare, roller och inställningar
  * **Editor:** Kan skapa och redigera innehåll men inte hantera systeminställningar
  * **User:** Kan använda systemet och skapa egen data
  * **External:** Begränsad åtkomst till specifika funktioner och data

* **Övrigt:**

  * App registrations för frontend och backend
  * MFA obligatoriskt
  * Roller skickas som claims i token

---

## 📧 Exchange Online-konfiguration

* **Azure:**

  * Systemkonton:

    * `no-reply@företag.se`
    * `support@företag.se`
  * Shared mailboxes för team
  * SPF, DKIM och DMARC korrekt konfigurerade

* **Java:**

  * Skicka e-post via SMTP

---

## Backend & integrationer

* **Azure:**

  * Azure SQL Database
  * Blob Storage
  * Hosting via Azure Container Apps

* **Java:**

  * API-logik
  * Databasaccess
  * Filhantering (upload/download)
  * Integration med Entra ID och Exchange

---

## Beroenden till Javagruppen

* **Autentisering:**

  * Azure tillhandahåller Entra ID och app registrations
  * Java implementerar OAuth2/OIDC och tokenhantering

* **Databas:**

  * Azure ansvarar för drift
  * Java ansvarar för queries och optimering

* **Storage:**

  * Azure tillhandahåller Blob Storage
  * Java hanterar filuppladdning och hämtning

* **Loggning:**

  * Java skickar loggar (med user-id och request-id)
  * Azure lagrar och analyserar via Application Insights

---

## Tekniska krav på Java

* Stateless API
* Tokenhantering (access/refresh tokens)
* Retry- och timeout-logik
* Strukturerad loggning
* Säker och effektiv databasåtkomst

---

## Risker

* Felaktig autentisering → blockerar hela systemet
* Ineffektiv databasåtkomst → prestandaproblem
* Felaktig filhantering → påverkar lagring/CDN
* Bristande loggning → svår felsökning

---

## ✅ Sammanfattning

* **Azure:** ansvarar för infrastruktur, drift, säkerhet, identitet, e-post och backup
* **Java:** ansvarar för applikation, affärslogik och integrationer
* **Beroenden:** korrekt integration mellan Java och Azure-tjänster är kritisk

👉 Tydlig ansvarsfördelning minskar risk och möjliggör snabbare utveckling av MVP

👉 Dokumentet uppfyller nu **alla fyra ursprungliga krav**:

1. Infrastrukturkrav (SLA, skalning, backup, säkerhet)
2. Entra ID-struktur
3. Exchange Online-konfiguration
4. Beroenden till Javagruppen

## ✅ Kort slutsats

* **Azure:** ansvarar för plattform, säkerhet, drift
* **Java:** ansvarar för applikationslogik och integrationer

👉 Tydlig ansvarsfördelning minskar risk och snabbar upp MVP