# 📱 MDM-policy – Enhetshantering

## 🎯 Syfte

Denna MDM-policy beskriver hur organisationens enheter hanteras, säkras och kontrolleras via Intune och Entra ID. Syftet är att säkerställa att endast godkända, compliant och riskgodkända enheter får åtkomst till systemets resurser, API:er och data.

Policyn bygger på en Zero Trust-modell där ingen enhet eller användare tillåts åtkomst utan verifierad identitet, enhetsstatus och riskbedömning.

---

# 🧭 Systemöversikt

Enhetshanteringen är baserad på Zero Trust och består av följande komponenter:

* Intune (MDM/MAM – enhets- och applikationshantering)
* Entra ID (identitet, autentisering och Conditional Access)
* Azure App Service (API-åtkomst)
* Azure Static Web Apps (frontend-åtkomst)
* Azure SQL Database och Blob Storage (via backend)
* Azure Key Vault (hemligheter och nycklar)
* Azure Monitor och Application Insights (säkerhets- och åtkomstövervakning)

---

# 👥 Ansvarsfördelning

| Område                 | Ansvar    |
| ---------------------- | --------- |
| MDM-policy             | MOV-team  |
| Enhetsregistrering     | MOV-team  |
| Conditional Access     | MOV-team  |
| Säkerhetskonfiguration | MOV-team  |
| Compliance-regler      | MOV-team  |
| Incidenthantering      | MOV-team  |
| Applikationskrav       | Java-team |

---

# 🚨 Enhetshantering & övervakning

## 📊 Övervakningsverktyg

Enheter, risk och åtkomst övervakas via:

* Intune Compliance Reports
* Entra ID Sign-in Logs
* Conditional Access logs
* Azure Monitor
* Application Insights

---

## 🔔 Säkerhetshändelser

| Typ              | Beskrivning                            |
| ---------------- | -------------------------------------- |
| Blockerad        | Enhet nekas åtkomst till systemet      |
| Icke-compliant   | Enhet uppfyller inte säkerhetskrav     |
| Risk             | Misstänkt eller riskbaserad inloggning |
| Policy-avvikelse | Enhet bryter mot MDM-regler            |

---

# 📌 Enhetskrav

## 🖥 Tillåtna enheter

Endast följande enheter tillåts:

* Windows 10/11 (företagsägda eller registrerade)
* macOS (via Intune enrollment)
* iOS / Android (endast compliant BYOD-enheter)

---

## 🔴 Blockerade enheter

Följande enheter nekas alltid åtkomst:

* Rootade eller jailbreakade enheter
* Enheter utan Intune-registrering
* Okända eller oidentifierade enheter
* Enheter markerade som “non-compliant”
* Enheter med hög säkerhetsrisk i Entra ID

---

# 🔐 Registrering & enrollment

## Obligatoriskt krav

* Entra ID Join eller Hybrid Join krävs
* Intune MDM enrollment är obligatoriskt
* Automatisk registrering via Entra ID aktiveras

## Regel

* Endast registrerade och compliant enheter får åtkomst till systemet
* Enhet måste vara “Compliant” innan access tillåts

---

# 🧪 Compliance-policy (MDM-regler)

## 🖥 Windows / macOS

### Krav

* BitLocker (Windows) / FileVault (macOS)
* Microsoft Defender aktivt
* Brandvägg aktiverad
* Senaste säkerhetsuppdateringar installerade

### Blockeras vid

* Saknad kryptering
* Föråldrat operativsystem
* Saknade säkerhetsuppdateringar
* Manipulerat operativsystem

---

## 📱 Mobile (iOS / Android)

### Krav

* PIN-kod (minst 6 siffror)
* Enhetskryptering aktiverad
* Ingen jailbreak/root
* Godkänd enhetsintegritet

---

# 🚪 Conditional Access (Zero Trust)

## Grundprincip

Ingen åtkomst beviljas utan att samtliga villkor är uppfyllda.

## Åtkomstkrav

För åtkomst krävs:

* Entra ID autentisering
* MFA (Multi-Factor Authentication)
* Compliant device (Intune)
* Godkänd inloggningsrisk (Entra risk engine)

## Policy enforcement

* **Compliant = full access**
* **Non-compliant = blockad åtkomst**
* **Unknown device = challenge + begränsad åtkomst**

## Gäller för

* Azure App Service API
* Azure OpenAI (via backend)
* Azure SQL (via backend)
* Azure Static Web Apps (adminfunktioner)

---

# 🔐 App Protection (MAM – BYOD)

För privata enheter gäller:

* Ingen kopiering av företagsdata till privata appar
* App PIN krävs
* Krypterad applikationsdata
* Remote wipe av företagsdata möjlig (utan att påverka privat data)

---

# 🌐 Zero Trust-princip

Enhetsåtkomst baseras på:

* Identitet (Entra ID)
* Enhetsstatus (Intune compliance)
* Risknivå (Conditional Access)
* Applikationsbehörighet (RBAC)

👉 Ingen enhet eller användare är betrodd som standard.

---

# 📊 Övervakning & loggning

## Övervakningsnivåer

* Device compliance (Intune)
* Identity risk (Entra ID)
* Sign-in logs (Entra ID)
* Applikationsaktivitet (Application Insights)

## Spåras

* Inloggningsförsök per enhet
* Blockerade enheter och orsaker
* Compliance-status i realtid
* Riskbaserade inloggningar
* Policy-brott

---

# 🔐 Säkerhetsprinciper

## Autentisering

* Entra ID SSO
* MFA obligatoriskt
* OAuth2 / OpenID Connect

---

## Åtkomstkontroll

* Least privilege (RBAC)
* Conditional Access enforcement
* Device compliance krävs alltid

---

## Enhetssäkerhet

* Kryptering obligatorisk
* Endast godkända enheter får access
* Riskbaserad blockering aktiverad
* Kontinuerlig compliance-verifiering

---

# 🚨 Incidenthantering

## 1. Identifiering

* Intune markerar non-compliant enhet
* Entra ID risk alert triggas
* Avvikande inloggning upptäcks

---

## 2. Klassificering

| Nivå  | Beskrivning                             |
| ----- | --------------------------------------- |
| Sev 1 | Komprometterad enhet eller aktiv attack |
| Sev 2 | Icke-compliant enhet med åtkomstförsök  |
| Sev 3 | Policyavvikelse utan säkerhetspåverkan  |
| Sev 4 | Information / observation               |

---

## 3. Åtgärd

MOV-team ansvarar för:

* Omedelbar blockering av enhet
* Återkallelse av tokens (sign-out)
* Device wipe vid behov
* Policyjustering i Intune
* Incidentanalys

---

## 4. Kommunikation

* Incident loggas i Azure Monitor
* MOV-team notifieras
* Berörda användare informeras vid behov

---

# 🔄 Policy deployment & ändringar

## Distribution

* Intune används för policy rollout
* Ändringar sker kontrollerat via MOV-team

## Uppdateringsprocess

* Versionering av policyer
* Pilot → staged rollout → full deployment
* Verifiering via compliance dashboards

---

# 📈 Skalning & tillgänglighet

* Intune skalar globalt utan lokal infrastruktur
* Entra ID hanterar autentisering i realtid
* Conditional Access utvärderas per request
* Policy enforcement sker dynamiskt

---

# 📋 Kontrollpunkter

Daglig övervakning:

* Antal icke-compliant enheter
* Blockerade inloggningar
* Riskbaserade sign-ins
* Policy-fel i Intune

---

# 🧯 Disaster Recovery (DR)

Vid säkerhetsincident:

1. Blockera komprometterade enheter
2. Inaktivera eller justera Conditional Access
3. Tvinga global sign-out
4. Återställ enheter via Intune
5. Revalidera compliance-status

---

# 📌 Sammanfattning

MDM-lösningen bygger på Intune och Entra ID och säkerställer att endast säkra, compliant och riskgodkända enheter får åtkomst till systemet.

Systemet är designat för:

* Zero Trust-arkitektur
* strikt enhets- och identitetskontroll
* kontinuerlig compliance-övervakning
* riskbaserad åtkomststyrning
* full integration med Azure-plattformen