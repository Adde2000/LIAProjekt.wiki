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

# Säkerhetsgrupper (NSG)

## 1. Översikt

| NSG           | Kopplad till | Syfte                                                     |
| ------------- | ------------ | --------------------------------------------------------- |
| `nsg-app`     | snet-app     | Skyddar App Service-nätverk och styr trafik in/ut         |
| `nsg-private` | snet-private | Skyddar privata resurser och blockerar all direkt åtkomst |

---

## 2. NSG – snet-app (`nsg-app`)

| Regel             | Riktning | Källa       | Destination  | Port | Tillåt | Syfte                                 |
| ----------------- | -------- | ----------- | ------------ | ---- | ------ | ------------------------------------- |
| Allow-HTTPS-In    | Inbound  | Internet    | App Service  | 443  | Ja     | Tillåter användare att nå appen       |
| Allow-Private-Out | Outbound | App Service | snet-private | 443  | Ja     | Låter appen nå privata resurser       |
| Deny-All-In       | Inbound  | Any         | Any          | Any  | Nej    | Blockerar all annan inkommande trafik |
| Deny-All-Out      | Outbound | Any         | Any          | Any  | Nej    | Blockerar all annan utgående trafik   |

---

## 3. NSG – snet-private (`nsg-private`)

| Regel        | Riktning | Källa    | Destination       | Port       | Tillåt | Syfte                              |
| ------------ | -------- | -------- | ----------------- | ---------- | ------ | ---------------------------------- |
| Allow-App-In | Inbound  | snet-app | Private Endpoints | 443 / 1433 | Ja     | Endast app får nå privata resurser |
| Deny-All-In  | Inbound  | Any      | Any               | Any        | Nej    | Blockerar all direkt åtkomst       |
| Deny-All-Out | Outbound | Any      | Any               | Any        | Nej    | Förhindrar all utgående trafik     |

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