# Azure-arkitekturdiagram

[![Min bild](https://github.com/user-attachments/assets/d29b6951-9141-4219-abae-6a5a55f61ffd)](https://github.com/user-attachments/assets/d29b6951-9141-4219-abae-6a5a55f61ffd)

# Nätverkssegmentering

## 1. Översikt

| Segment         | Innehåll                                                         | Roll                                                                         |
| --------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| Publikt segment | App Service                                                      | Tar emot trafik från användare och exponerar API och frontend till användare |
| Privat segment  | SQL Database, Blob Storage, Key Vault, Service Bus, Azure OpenAI | Skyddar backend-resurser samt data och interna tjänster                      |



---

## 2. Virtuellt nätverk

| VNet        | Adressrymd  | Syfte                                  |
| ----------- | ----------- | -------------------------------------- |
| `vnet-prod` | 10.0.0.0/16 | Huvudnätverk för alla privata resurser |

---

## 3. Subnät

| Subnät         | Adressrymd  | Innehåll                | Syfte                                                                                             |
| -------------- | ----------- | ----------------------- | ------------------------------------------------------------------------------------------------- |
| `snet-app`     | 10.0.1.0/24 | App Service integration | Gör det möjligt för appen att kommunicera med och nå privata resurser                             |
| `snet-private` | 10.0.2.0/24 | Private Endpoints       | Skyddar backend-resurser samt data och interna tjänster genom att isolera dem från direkt åtkomst |

---

## 4. Kommunikationsmodell

| Från        | Till                                                | Tillåtet                                 |
| ----------- | --------------------------------------------------- | ---------------------------------------- |
| Användare   | App Service                                         | HTTPS (443)                              |
| App Service | SQL Database                                        | Ja (via Private Endpoint)                |
| App Service | Blob Storage                                        | Ja (via Private Endpoint)                |
| App Service | Key Vault                                           | Ja (via Private Endpoint)                |
| App Service | Service Bus                                         | Ja (kräver Premium för Private Endpoint) |
| App Service | Azure OpenAI                                        | Ja (via Private Endpoint)                |
| Internet    | SQL / Blob / Key Vault / Service Bus / Azure OpenAI | Nej                                      |

---

## 5. Segmenteringsprinciper

| Princip            | Förklaring                                |
| ------------------ | ----------------------------------------- |
| En publik ingång   | Endast App Service är exponerad           |
| Privat data        | Alla datatjänster ligger i privat segment |
| Isolerad åtkomst   | Kommunikation sker via Private Endpoints  |
| Minimal exponering | Endast HTTPS (443) utifrån                |

---

## 6. Sammanfattning

* 1 VNet: `10.0.0.0/16`
* 2 subnät:

  * App: `10.0.1.0/24`
  * Private endpoints: `10.0.2.0/24`
* Endast App Service är publik
* All data och backend är privat och skyddad

# Säkerhetsgrupper (NSG)

## 1. Översikt

| NSG           | Kopplad till | Syfte                                                     |
| ------------- | ------------ | --------------------------------------------------------- |
| `nsg-app`     | snet-app     | Skyddar App Service-nätverk och styr trafik in/ut         |
| `nsg-private` | snet-private | Skyddar privata resurser och blockerar all direkt åtkomst |

---

## 2. NSG – snet-app (`nsg-app`)

| Regel                         | Riktning | Källa       | Destination          | Port | Tillåt | Syfte                                                                                 |
| ----------------------------- | -------- | ----------- | -------------------- | ---- | ------ | ------------------------------------------------------------------------------------- |
| Allow-HTTPS-In                | Inbound  | Internet    | App Service          | 443  | Ja     | Tillåter användare att nå appen                                                       |
| Allow-App-To-PrivateEndpoints | Outbound | 10.0.1.0/24 | 10.0.2.0/24          | 443  | Ja     | Tillåter App Service att nå Private Endpoints (Key Vault, SQL, Storage, Azure OpenAI) |
| Allow-DNS                     | Outbound | 10.0.1.0/24 | 168.63.129.16        | 53   | Ja     | Tillåter DNS resolution för Private Endpoints                                         |
| Allow-AzureAD                 | Outbound | 10.0.1.0/24 | AzureActiveDirectory | 443  | Ja     | Möjliggör login, OAuth och tokenhantering                                             |
| Allow-Internet-HTTPS          | Outbound | 10.0.1.0/24 | Internet             | 443  | Ja     | Tillåter externa API-anrop vid behov                                                  |
| Deny-All-In                   | Inbound  | Any         | Any                  | Any  | Nej    | Blockerar all annan inkommande trafik                                                 |
| Deny-All-Out                  | Outbound | Any         | Any                  | Any  | Nej    | Blockerar all annan utgående trafik                                                   |

---

## 3. NSG – snet-private (`nsg-private`)

| Regel                         | Riktning | Källa       | Destination | Port      | Tillåt | Syfte                                                                                                            |
| ----------------------------- | -------- | ----------- | ----------- | --------- | ------ | ---------------------------------------------------------------------------------------------------------------- |
| Allow-App-To-PrivateResources | Inbound  | 10.0.1.0/24 | 10.0.2.0/24 | 443, 1433 | Ja     | Tillåter endast App Service att nå privata resurser (Azure Key Vault, Azure SQL Database, Storage, Azure OpenAI) |
| Deny-All-Inbound              | Inbound  | Any         | Any         | Any       | Nej    | Blockerar all direkt åtkomst till privata resurser                                                               |

---

## 4. Trafikprinciper

| Princip                      | Förklaring                                            |
| ---------------------------- | ----------------------------------------------------- |
| Endast App Service är publik | All annan trafik blockeras                            |
| Privat åtkomst via VNet      | Datatjänster nås endast internt                       |
| Default deny                 | All trafik blockeras om den inte är explicit tillåten |
| Minsta möjliga åtkomst       | Endast nödvändiga portar öppnas                       |

---

## 5. Sammanfattning

* 2 NSG: `nsg-app` och `nsg-private`
* Endast HTTPS (443) från internet till App Service
* App Service får endast prata med privata resurser via tillåtna portar
* Alla privata resurser är helt isolerade från internet
* Default deny överallt för maximal säkerhet

---

# Teams-struktur

## 1. Översikt

| Team                  | Syfte                                    |
| --------------------- | ---------------------------------------- |
| Projekt JIN24 / MOV24 | Gemensamt projektteam för hela lösningen |

---

## 2. Kanaler

| Kanal                         | Syfte                                                                    |
| ----------------------------- | ------------------------------------------------------------------------ |
| General                       | Övergripande kommunikation, beslut och samordning mellan JIN24 och MOV24 |
| JIN24 – Backend (Java)        | API, affärslogik, integrationer och kodleverans                          |
| JIN24 – Frontend              | UI och användarflöden                                                    |
| MOV24 – Azure & Infrastruktur | App Service, nätverk, SQL, Storage, Key Vault                            |
| MOV24 – CI/CD                 | Uppsättning, drift och underhåll av pipelines och releaseflöden          |
| MOV24 – Säkerhet              | Entra ID, RBAC, NSG, policies och säkerhetsdesign                        |
| MOV24 – Drift & Monitoring    | Azure Monitor, Application Insights, loggar och incidenter               |
| Integrationer                 | Service Bus, API Management, Exchange Online, OpenAI                     |
| Dokumentation                 | Arkitektur, krav och gemensam teknisk dokumentation                      |

---

# SharePoint – dokumentlager

## Struktur

| Bibliotek                   | Innehåll                                               |
| --------------------------- | ------------------------------------------------------ |
| Projektstyrning             | Planering, tidslinjer, status och rapporter            |
| Arkitektur                  | Systemdesign och helhetsarkitektur                     |
| Krav                        | Funktionskrav och tekniska krav                        |
| JIN24 - Backend             | Java, API, databas och affärslogik                     |
| JIN24 - Frontend            | UI och klientlogik                                     |
| MOV24 - Azure Infrastruktur | App Service, nätverk, Storage, SQL, Key Vault          |
| MOV24 - Säkerhet            | Entra ID, NSG, RBAC och policies                       |
| MOV24 - CI/CD               | Pipelines, build, release och underhåll                |
| Integrationer               | Service Bus, OpenAI, API Management, Exchange Online   |
| Drift & Monitoring          | Azure Monitor, Application Insights, incidenthantering |
| Möten & beslut              | Protokoll och beslut                                   |

---

## Sammanfattning

* 1 gemensamt Teams för JIN24 och MOV24
* Tydlig uppdelning mellan utveckling, infrastruktur, säkerhet och drift
* MOV24 ansvarar för Azure, säkerhet, drift och CI/CD
* JIN24 ansvarar för applikationsutveckling och kodleverans
* Fokus på enkelhet, spårbarhet och tydligt samarbete