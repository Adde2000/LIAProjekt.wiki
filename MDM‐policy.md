# MDM-policy för projektets enheter

## Syfte

Syftet med denna MDM-policy är att säkerställa att alla enheter som används för åtkomst till systemet är:

* säkra
* kontrollerade
* compliant (uppfyller säkerhetskrav)
* skyddade mot dataförlust och obehörig åtkomst

Policyn gäller alla enheter som används för utveckling, administration eller åtkomst till plattformen.

---

# Omfattning

Policyn gäller för:

* arbetsdatorer (Windows/macOS)
* mobila enheter (iOS/Android)
* utvecklingsmaskiner
* administrativa enheter
* BYOD (Bring Your Own Device) om det tillåts

---

# MDM-lösning

## Microsoft Intune (Entra ID MDM)

Alla enheter hanteras via:

* Microsoft Intune
* Microsoft
* Microsoft Entra ID

---

# Registreringskrav

Alla enheter måste:

* vara registrerade i Intune
* vara kopplade till Entra ID-tenant (`CampusMolndal.onmicrosoft.com`)
* vara godkända innan åtkomst till systemet ges
* uppfylla compliance policies

---

# Säkerhetskrav (Device Compliance)

En enhet måste uppfylla följande krav för att få åtkomst:

## Basnivå

* PIN eller biometrisk autentisering krävs
* Full disk encryption aktiverad
* Skärmlås efter max 5 minuter inaktivitet
* Senaste OS-version eller senaste säkerhetsuppdateringar

---

## Skyddskrav

* Antivirus/Endpoint protection aktiv (t.ex. Microsoft Defender)
* Ingen jailbreak/root tillåten
* Brandvägg aktiverad
* OS-integritetskontroller aktiva

---

## Identitet

* Inloggning via Microsoft Entra ID
* MFA obligatoriskt
* Conditional Access kräver compliant device

---

# Åtkomstkontroll

Endast enheter som är:

* compliant i Intune
* registrerade i rätt tenant
* autentiserade via Entra ID

får åtkomst till:

* Azure App Service (API)
* Azure Static Web Apps
* Azure SQL Database
* Azure Blob Storage
* Azure OpenAI

---

# Begränsningar

Följande är inte tillåtet:

* åtkomst från okända enheter
* åtkomst från icke-registrerade BYOD-enheter
* avstängd MDM-agent
* manipulerad device compliance status
* root/jailbreakade enheter

---

# Policy för mobila enheter

Mobila enheter måste:

* vara registrerade i Intune Company Portal
* ha PIN/biometri aktiverat
* ha krypterad lagring
* kunna remote wipe aktiveras

---

# Policy för utvecklingsenheter

Utvecklingsmaskiner måste:

* vara Intune-managed
* ha säker utvecklingsmiljö
* använda SSO via Entra ID
* ha restriktioner för lokala adminrättigheter
* använda VPN eller Private Endpoints vid behov

---

# Conditional Access (åtkomstregler)

Åtkomst till systemet kräver:

* compliant device
* MFA
* inloggning via Entra ID
* godkänd risknivå (sign-in risk evaluation)

Exempelregel:

* Blockera alla icke-compliant enheter
* Tillåt endast registrerade devices för backend/API

---

# Säkerhet & skydd

MDM skyddar mot:

* dataläckage
* stulna credentials
* komprometterade enheter
* obehörig åtkomst till Azure-resurser

Integration med:

* Azure Monitor
* Application Insights
* Entra ID sign-in logs

---

# Incidenthantering (MDM)

Vid misstänkt komprometterad enhet:

1. Enhet blockeras via Intune
2. Sessioner loggas ut via Entra ID
3. Access tokens revokeras
4. Remote wipe kan utföras
5. Incident loggas i Azure Monitor

---

# Efterlevnad & kontroll

* Compliance kontrolleras automatiskt
* Enheter som inte uppfyller krav blockeras direkt
* Regelbundna audits via Intune
* Loggning av device access i Entra ID

---

# Sammanfattning

MDM-policy säkerställer att:

* endast säkra enheter får åtkomst
* alla devices är kontrollerade via Microsoft Intune
* autentisering sker via Microsoft Entra ID
* Conditional Access skyddar hela plattformen
* incidenter kan hanteras snabbt genom remote actions