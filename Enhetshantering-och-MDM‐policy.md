# 📱 MDM-policy – Enhetshantering

## 🎯 Syfte

Denna MDM-policy beskriver hur organisationens enheter hanteras, säkras och kontrolleras via Microsoft Intune och Microsoft Entra ID. Syftet är att säkerställa att endast godkända och säkra enheter får åtkomst till systemets resurser, API:er och data.

---

# 🧭 Systemöversikt

Enhetshanteringen är baserad på Microsofts Zero Trust-modell och består av:

* Microsoft Intune (MDM/MAM)
* Microsoft Entra ID (identitethantering och Conditional Access)
* Azure App Service (API-åtkomst)
* Azure Static Web Apps (frontend-åtkomst)
* Azure SQL Database och Blob Storage (via backend)
* Azure Key Vault (säkerhetsnycklar)
* Azure Monitor och Application Insights (övervakning av inloggning och enheter)

---

# 👥 Ansvarsfördelning

| Område                    | Ansvar    |
| ------------------------- | --------- |
| MDM-policy                | MOV-team  |
| Enhetsregistrering        | MOV-team  |
| Conditional Access        | MOV-team  |
| Säkerhetskonfiguration    | MOV-team  |
| Applikationskrav          | Java-team |
| Compliance-implementering | MOV-team  |
| Incidenthantering         | MOV-team  |

---

# 🚨 Enhetshantering & övervakning

## 📊 Verktyg

Enheter och åtkomst övervakas via:

* Microsoft Intune
* Microsoft Entra ID Sign-in logs
* Azure Monitor
* Application Insights
* Conditional Access logs

---

## 🔔 Larm och händelser

| Typ            | Beskrivning               |
| -------------- | ------------------------- |
| Blockerad      | Enhet nekas åtkomst       |
| Icke-compliant | Enhet uppfyller inte krav |
| Risk           | Misstänkt inloggning      |
| Policy-fel     | Felaktig konfiguration    |

---

# 📌 Enhetskrav

## 🖥 Tillåtna enheter

* Windows 10/11 (företagsägda eller registrerade)
* macOS (via Intune enrollment)
* iOS / Android (endast godkända BYOD-enheter)

---

## 🔴 Blockerade enheter

* Rootade eller jailbreakade enheter
* Enheter utan Intune-registrering
* Okända eller oidentifierade enheter
* Enheter utan compliance-status

---

# 🔐 Registrering & enrollment

## Obligatoriskt

* Microsoft Entra ID Join eller Hybrid Join
* Intune MDM enrollment krävs för alla enheter
* Automatisk registrering via Entra ID

## Policy

* Endast registrerade enheter får åtkomst till systemet
* Enheter måste vara markerade som “Compliant” innan inloggning tillåts

---

# 🧪 Compliance-policy (MDM-regler)

## 🖥 Windows / macOS

### Krävs:

* BitLocker (Windows) / FileVault (macOS)
* Antivirus aktivt (Microsoft Defender)
* Firewall aktiverad
* Senaste säkerhetsuppdateringar installerade

### Blockeras vid:

* Saknad kryptering
* Föråldrat operativsystem
* Avsaknad av säkerhetsuppdateringar
* Manipulerat operativsystem

---

## 📱 Mobile (iOS / Android)

### Krävs:

* PIN-kod (minst 6 siffror)
* Enhetskryptering aktiverad
* Ingen jailbreak/root
* Enhetsintegritetskontroll godkänd

---

# 🚪 Conditional Access (Zero Trust)

## Grundprincip

Ingen åtkomst till systemet utan verifierad enhet.

## Krävs för åtkomst:

* Microsoft Entra ID autentisering
* MFA (Multi-Factor Authentication)
* Compliant device (Intune)
* Godkänd inloggningsrisk

## Gäller för:

* Azure App Service API
* Azure OpenAI
* Azure SQL via backend
* Azure Static Web Apps (adminfunktioner)

---

# 🔐 App Protection (MAM – BYOD)

## För privata enheter:

* Ingen kopiering av företagsdata till privata appar
* App-PIN krävs
* Krypterad applikationsdata
* Remote wipe av företagsdata möjligt

---

# 🌐 Zero Trust-princip

Enhetsåtkomst bygger på:

* Identitet (Entra ID)
* Enhetstillstånd (Intune)
* Riskanalys (Conditional Access)
* Applikationsbehörighet (RBAC)

👉 Ingen enhet litas på automatiskt

---

# 📊 Övervakning & loggning

## Verktyg

* Intune Compliance Reports
* Entra ID Sign-in Logs
* Azure Monitor
* Application Insights

## Spåras:

* Inloggningsförsök per enhet
* Blockerade enheter
* Compliance-status
* Riskbaserade inloggningar

---

# 🔐 Säkerhetsprinciper

## Autentisering

* Entra ID SSO
* MFA obligatoriskt
* Tokenbaserad åtkomst (OAuth2 / OIDC)

---

## Åtkomstkontroll

* Least privilege (RBAC)
* Conditional Access policy enforcement
* Device compliance krävs alltid

---

## Enhetssäkerhet

* Kryptering obligatorisk
* Ingen åtkomst från osäkra enheter
* Säkerhetsstatus kontrolleras vid varje inloggning

---

# 🚨 Incidenthantering

## 1. Identifiering

* Enhet blockeras i Intune
* Risk alert i Entra ID
* Avvikande inloggning upptäcks

---

## 2. Klassificering

* Sev 1: Komprometterad enhet
* Sev 2: Icke-compliant enhet med åtkomstförsök
* Sev 3: Policyavvikelse
* Sev 4: Information

---

## 3. Åtgärd

MOV-team ansvarar för:

* blockering av enhet
* borttagning av åtkomst
* tvingad sign-out
* device wipe (vid behov)
* policyjustering

---

## 4. Kommunikation

* Incident loggas i Azure Monitor
* MOV-team informeras
* Berörda användare notifieras

---

# 🔄 Policy deployment & ändringar

## Distribution

* Intune används för policy rollout
* Ändringar sker kontrollerat via MOV-team

## Uppdatering

* Policies versioneras
* Rollout sker stegvis (pilot → full deployment)
* Regression test av access flows

---

# 📈 Skalning & tillgänglighet

* Intune hanterar global enhetsregistrering
* Entra ID hanterar autentisering i realtid
* Conditional Access skalar automatiskt
* Ingen lokal infrastruktur krävs

---

# 📋 Kontrollpunkter

Daglig kontroll:

* Antal icke-compliant enheter
* Blockerade inloggningar
* Riskbaserade sign-ins
* Policy-fel i Intune

---

# 🧯 Disaster Recovery (DR)

Vid policy- eller säkerhetsincident:

1. Blockera komprometterade enheter
2. Inaktivera Conditional Access-policy vid behov
3. Tvinga sign-out av sessions
4. Återställ enheter via Intune
5. Revalidera compliance-status

---

# 📌 Sammanfattning

MDM-lösningen bygger på Microsoft Intune och Entra ID och säkerställer att endast säkra och godkända enheter får åtkomst till systemet.

Systemet är designat för:

* Zero Trust-arkitektur
* strikt enhetskontroll
* kontinuerlig compliance-övervakning
* automatisk blockering av osäkra enheter
* full integration med Azure-plattformen