# CMPDT — Detailed Component Connections Diagram

This is the most comprehensive visualization of how CMPDT components are wired together — it shows every major connection between the SPA, the three backend APIs, the background jobs, and all data stores, with the actual API endpoints and data-access mechanisms labelled on every edge.

---

## The Diagram

![CMPDT Detailed Component Connections](diagrams/09-detailed-component-connections.png)

> **Tip:** Open the PNG directly at [diagrams/09-detailed-component-connections.png](diagrams/09-detailed-component-connections.png) for full resolution (4000×3400px).
> The Mermaid source is at [diagrams/09-detailed-component-connections.mmd](diagrams/09-detailed-component-connections.mmd) — edit it and re-render with `mmdc` if you need changes.

---

## How to Read It

### Colour Legend

| Colour | Layer |
|---|---|
| 🔵 Teal (light) | User-facing tools (inside the Angular SPA) |
| 🟢 Dark green | Admin / config pages (inside the Angular SPA) |
| 🟦 Royal blue | MSAL authentication module |
| 🟩 Dark teal | Request Management API (controllers, services, infrastructure) |
| 🟣 Purple | Site Assessment API |
| 🟠 Orange | User Management API |
| 🟪 Deep purple | Background jobs (Azure Functions + WebJobs) |
| 🌲 Forest green | Cosmos DB containers |
| ⬛ Dark slate | Azure SQL tables |
| 🟢 Teal green | Azure Table Storage tables |
| 🔷 Steel blue | Azure Blob Storage |
| 🟥 Burnt orange | External services (Azure AD, SendGrid, MS Graph) |

### Arrow Styles

| Style | Meaning |
|---|---|
| **Solid arrow** (→) | Active, direct call — HTTP REST, EF Core query, SDK call |
| **Dotted arrow** (⇢) | Indirect / data-driven trigger — e.g. Calculation Function reads Cosmos DB (no HTTP call made) |
| **Thick red arrow** (==>) | **Cross-component dependency inside the SPA** — flagged specifically because it's the only case where two user-facing tools share backend data |

Every arrow is labelled with:
- The **mechanism** (HTTP REST, EF Core, Azure Storage SDK, Microsoft Graph SDK, etc.)
- The **API route** or **container/table** the call targets

---

## Key Connection Groups Visualized

### 1. Authentication Flow
```
SPA · MSAL  ⇄  Azure AD   (MSAL OAuth2 / OIDC + JWT Bearer returned)
```
Every HTTP call from SPA → API carries the JWT Bearer token obtained here.

### 2. SPA → Backend APIs (HTTP REST, JWT-authenticated)
Each user-facing tool calls specific endpoints:
- **Store Requests** → `api/newstorerequests`, `api/fileupload`, `api/stepactionadmin`, plus `directory/userconfigroles` on the User Mgmt API
- **CMP Simulation** → `api/masterdata/*`, `api/cmptemplate/*`, `api/calculation/result`, `api/calculation/cache/*`, `api/calculatedfield`
- **Parking Simulation** → `api/calculation/result`, `api/newstorerequests/genarateSimulationeExcel`
- **StRtS Simulation** → `api/strtssimulation/*`, `api/CMPDTInsights/getinsightdata`
- **Capacity Assessment** → `api/strtssimulation/savestrtssimulation`, `api/strtssimulation/generateexceldata`, `api/calculation/result`
- **SAT** → Site Assessment API endpoints (assessments, questionnaire, sitedetails, responseoptions)
- **Master Data Admin** → `api/admin/*`, `api/masterdata/*`, `api/cmptemplate/*`
- **User Management** → `directory/userconfigroles`, `directory/users` on User Mgmt API

### 3. The One Cross-Component SPA Link (highlighted red)
**Capacity Assessment → StRtS Simulation.**
Capacity Assessment persists its output into the same Table Storage table (`StRtsSimulation`) that StRtS reads from. This is the only place where one user-facing tool feeds data directly into another.

### 4. Request Management API → Data Stores
Internal flow: `Controllers → Services → Infrastructure`, where Infrastructure holds:
- `CosmosCmpContext` — EF Core Cosmos provider → `Requests`, `SDTRequests`, `Calculations`
- `DimensionSqlDbContext` — EF Core SQL provider → `DimensioningData` and 11 other tables
- `CloudTableManager` — Azure Storage SDK → 18 Table Storage tables
- Controllers directly call Blob Storage SDK for file uploads, and the SendGrid SDK for emails

### 5. Site Assessment API → Data Stores
- Cosmos DB `QuestionResponse` and `Assessment` containers (via `QuestionService`, `AssessmentService`)
- Azure Blob Storage for uploaded site documents
- **Completely isolated** from the `Requests` container — SAT has no data connection to the rest of the system.

### 6. User Management API → Microsoft Graph
Calls Microsoft Graph SDK for user directory, groups, and role lookups. Graph itself delegates to Azure AD.

### 7. Calculation Function (asynchronous)
- **Triggered by** a new/updated document in Cosmos `Requests` (dotted arrow)
- **Reads** formulas, parameters, split-share, and storage-volume data from Azure Table Storage
- **Reads/writes** `DimensioningData` in Azure SQL
- **Writes** calculation output back to Cosmos `Calculations`
- The Request Management API then reads `Calculations` when the SPA asks for results (completes the loop)

### 8. AutoArchive WebJob (scheduled)
- Reads eligible `Requests` from Cosmos on a schedule
- Updates the archive flag on the same documents
- Syncs archive state into Azure SQL (`Newstorerequest`, `StoreRequestsxStatus`) for reporting

### 9. Archive Email Notification (Function + WebJob)
- Reads newly archived `Requests` from Cosmos
- Reads the email template from Table Storage `AutoEmailContent`
- Sends emails via SendGrid

---

## The Integration Backbone (in one sentence)

> **Cosmos DB `Requests` is the hub** — it is written by the SPA (via Request Mgmt API), read by the Calculation Function and the two archive jobs, and its downstream results in `Calculations` + Azure SQL `DimensioningData` are read back by multiple SPA tools (CMP Simulation, Capacity Assessment, Reports).

---

## Why this structure?

| Question | Answer shown in the diagram |
|---|---|
| Do the APIs call each other? | **No.** Every API is its own Docker container. The SPA orchestrates. |
| What connects the APIs then? | **Cosmos DB.** Specifically the `Requests` container — it's the shared state. |
| Is SAT integrated with store requests? | **No.** SAT lives entirely on `QuestionResponse` + `Assessment` containers. It's a separate product sharing only the login and the UI shell. |
| How does a calculation happen? | SPA → Request Mgmt API → Cosmos `Requests` → Calculation Function (async, triggered) → reads Table Storage + SQL → writes Cosmos `Calculations` → SPA reads via Request Mgmt API. |
| How are archives notified? | AutoArchive WebJob flips the flag in Cosmos → Archive Email Notification reads changed docs → SendGrid delivers the email. |

---

## Files

| Path | Purpose |
|---|---|
| [diagrams/09-detailed-component-connections.mmd](diagrams/09-detailed-component-connections.mmd) | Mermaid source |
| [diagrams/09-detailed-component-connections.png](diagrams/09-detailed-component-connections.png) | Rendered PNG (4000×3400px, ~437KB) |
| [03-component-io-flows.md](03-component-io-flows.md) | Per-component input/output tables this diagram is based on |
| [01-component-interactions.md](01-component-interactions.md) | Detailed interaction table with source services and target databases |
