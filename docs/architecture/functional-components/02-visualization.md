# CMPDT — Functional Components Visualization

This document provides a visual map of all functional components in CMPDT, how they are grouped, and how they connect to each other and to the underlying data stores.

---

## Component Map

![CMPDT Functional Components Map](diagrams/08-functional-components-map.png)

---

## Reading the Diagram

### Colour Legend

| Colour | Group |
|---|---|
| 🔵 Blue | Angular SPA (browser layer) |
| 🩵 Teal | User-facing tools (within the SPA) |
| 🟢 Dark green | Admin & configuration pages (within the SPA) |
| 🟦 Dark teal | Backend APIs |
| 🟣 Purple | Background jobs (Azure Functions + WebJobs) |
| 🌲 Deep green | Data stores (Cosmos DB, SQL, Table Storage, Blob) |
| 🟠 Orange | External services (Azure AD, SendGrid, MS Graph) |

### Component Layers (top → bottom)

```
[ External Services ]          Azure AD · SendGrid · Microsoft Graph
        │
[ Angular SPA ]                User tools + Admin pages + MSAL auth
        │ HTTP REST (JWT)
[ Backend APIs ]               Request Mgmt API · SAT API · User Mgmt API
        │                              │                        │
[ Data Stores ] ◄──────────────────────┘            Microsoft Graph API
  Cosmos DB · Azure SQL
  Table Storage · Blob Storage
        │
[ Background Jobs ]            Calculation Function · AutoArchive WebJob
                               Archive Email Notification
```

### Key Flows

| Flow | Path |
|---|---|
| **User creates a store request** | Browser → Request Mgmt API → Cosmos DB (`Requests`) + SQL |
| **Calculation is triggered** | Cosmos DB (`Requests`) → Calculation Function → reads Table Storage (formulas) + SQL (dimensioning data) → writes Cosmos DB (`Calculations`) |
| **Request is auto-archived** | AutoArchive WebJob → reads Cosmos DB (`Requests`) → updates Cosmos DB + SQL |
| **Archive email is sent** | Archive Email Job → reads Cosmos DB (`Requests`) → SendGrid |
| **SAT questionnaire** | Browser → SAT API → Cosmos DB (`QuestionResponse`, `Assessment`) |
| **User lookup / role check** | Browser → User Mgmt API → Microsoft Graph → Azure AD |
| **File attachment** | Browser → Request Mgmt API or SAT API → Azure Blob Storage |
| **Master data admin** | Browser (Admin pages) → Request Mgmt API → Azure Table Storage |

---

## Source Files

| File | Purpose |
|---|---|
| `diagrams/08-functional-components-map.mmd` | Mermaid source for the diagram above |
| `diagrams/08-functional-components-map.png` | Rendered PNG (2800×2000px) |
| `01-component-interactions.md` | Detailed interaction table with source services and target databases |
