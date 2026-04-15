# Azure-arkitekturdiagram

[![Min bild](https://github.com/user-attachments/assets/d29b6951-9141-4219-abae-6a5a55f61ffd)](https://github.com/user-attachments/assets/d29b6951-9141-4219-abae-6a5a55f61ffd)

# Nätverkssegmentering

## 1. Översikt

| Segment         | Innehåll                                           | Roll                                                                         |
| --------------- | -------------------------------------------------- | ---------------------------------------------------------------------------- |
| Publikt segment | App Service                                        | Tar emot trafik från användare och exponerar API och frontend till användare |
| Privat segment  | SQL Database, Blob Storage, Key Vault, Service Bus | Skyddar backend-resurser samt data och interna tjänster                      |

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

| Från        | Till                   | Tillåtet                  |
| ----------- | ---------------------- | ------------------------- |
| Användare   | App Service            | HTTPS (443)               |
| App Service | SQL Database           | Ja (via Private Endpoint) |
| App Service | Blob Storage           | Ja                        |
| App Service | Key Vault              | Ja                        |
| App Service | Service Bus            | Ja                        |
| Internet    | SQL / Blob / Key Vault | Nej                       |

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