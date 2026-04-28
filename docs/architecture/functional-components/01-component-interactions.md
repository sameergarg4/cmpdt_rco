# CMPDT — Functional Components & Interactions

This document describes the high-level functional components of CMPDT and how they interact with each other.

---

## High-Level Components

### User-Facing Tools
| # | Component | Purpose |
|---|---|---|
| 1 | **Store Request Management** | Create and track new store dimensioning requests |
| 2 | **SDT Requests** | View and manage requests migrated from the legacy Store Dimensioning Tool |
| 3 | **CMP Simulation** | Simulate Customer Meeting Point layout configurations |
| 4 | **Parking Simulation** | Simulate parking capacity for a store site |
| 5 | **StRtS Simulation** | Store-to-Room-to-Space simulation for space allocation |
| 6 | **Site Assessment Tool (SAT)** | Questionnaire-driven feasibility assessment for a new site |
| 7 | **Capacity Assessment** | Capacity planning for store expansions or rebuilds |
| 8 | **CMP Dimensions / Reports** | Generate dimensioning reports and side-by-side comparisons |

### Platform Services
| # | Component | Purpose |
|---|---|---|
| 9 | **Request Management API** | Main backend — requests, calculations, master data, file uploads, email |
| 10 | **Site Assessment API** | Dedicated backend for SAT questionnaires, assessments, site details |
| 11 | **User Management API** | Azure AD / Microsoft Graph integration, role and group management |

### Background Processing
| # | Component | Purpose |
|---|---|---|
| 12 | **Calculation Function** | Azure Function that executes dimensioning calculations asynchronously |
| 13 | **AutoArchive WebJob** | Automatically archives completed/old requests on a schedule |
| 14 | **Archive Email Notification** | Sends email alerts when requests are archived |

### Admin & Configuration
| # | Component | Purpose |
|---|---|---|
| 15 | **Master Data Administration** | Manage templates, formulas, parameters, step actions (via Table Storage) |
| 16 | **Reporting & Insights** | CMPDT reports, comparison reports, Excel exports, user/status insights |

### One-Time / Ops Tools
| # | Component | Purpose |
|---|---|---|
| 17 | **SDT DB Migration** | One-time migration of legacy SDT database into CMPDT's SQL store |
| 18 | **CMP Data Migration** | One-time migration of CMP request data into Cosmos DB |

---

## How Components Interact

The three APIs are **independently deployed** and **do not call each other**. The Angular SPA and the shared data stores are what connect everything together.

### Interaction Principles

1. **Angular SPA is the primary orchestrator** — it calls all three APIs directly over HTTPS (no API gateway).
2. **Cosmos DB is the main integration bus** — it is the shared state between the APIs and background jobs.
3. **Background jobs are data-driven** — they do not expose endpoints; they react to data state in Cosmos DB and SQL.
4. **Azure AD is the identity fabric** — all components trust the same Azure AD tenant for authentication.

---

## Interaction Map

```
                        ┌──────────────────────────────────────┐
                        │         Angular SPA (Browser)        │
                        │  (MainUIApp + ASP.NET Core Shell)    │
                        └────────┬──────────┬──────────┬───────┘
                                 │ HTTP     │ HTTP     │ HTTP
                    ┌────────────▼──┐  ┌────▼────────┐ ┌▼────────────────┐
                    │  Request      │  │    SAT      │ │  User Mgmt      │
                    │  Management   │  │    API      │ │  API            │
                    │  API          │  │             │ │  (MS Graph)     │
                    └──┬──┬──┬──┬──┘  └──┬──┬───────┘ └─────────────────┘
                       │  │  │  │        │  │
              Cosmos DB │  │SQL│  │Table  │  │Cosmos DB
              (Requests)│  │   │  │Storage│  │(QuestionResponse
              (SDTReqs) │  │   │  │       │  │ Assessment)
                        │  │   │  │       │  │
              ┌─────────▼──▼───▼──▼─────────▼─▼────────────────┐
              │                    DATA STORES                   │
              │  Cosmos DB (CMPDBPROD)   Azure SQL (cmpdev3)    │
              │  Azure Table Storage     Azure Blob Storage      │
              └────────────────────┬────────────────────────────┘
                                   │ reads / writes
                    ┌──────────────▼──────────────────────┐
                    │         Background Jobs              │
                    │  Calculation Function  (Azure Fn)   │
                    │  AutoArchive WebJob                  │
                    │  Archive Email Notification          │
                    └─────────────────────────────────────┘
```

---

## Detailed Interaction Table

| From (Source Component) | Source Service / Code | To (Target) | Target Database / Service | Mechanism | Data / Purpose |
|---|---|---|---|---|---|
| Angular SPA | `shared/services/requests.service.ts` | Request Management API | — | HTTP REST (JWT Bearer) | Store requests, calculations, templates, master data, files, reports |
| Angular SPA | `shared/services/questions.service.ts`, `siteassessmentdetails.service.ts` | Site Assessment API | — | HTTP REST (JWT Bearer) | Questionnaires, assessments, site details, response options |
| Angular SPA | `shared/services/user.service.ts`, `graph.service.ts` | User Management API | — | HTTP REST (JWT Bearer) | User directory lookup, role/group management |
| Angular SPA | `shared/services/jwt.service.ts`, MSAL module | Azure AD (Microsoft Identity Platform) | — | MSAL OAuth2 / OIDC | Login, token acquisition, JWT validation |
| Request Management API | `Infrastructure/CosmosCmpContext.cs` → `Services/CacheService.cs`, `CommentService.cs` | Cosmos DB (`CMPDBPROD`) | Containers: `Requests`, `SDTRequests`, `Calculations` | EF Core Cosmos provider | Read/write store requests, SDT requests, calculation output cache |
| Request Management API | `Infrastructure/DimensionSqlDbContext.cs` → `Services/CMPDimensionReportService.cs` | Azure SQL (`cmpdev3`) | Tables: `DimensioningData`, `Newstorerequest`, `StoreRequestsxStatus`, `GroupAccess` | EF Core SQL provider | Dimensioning output, request status, group access control |
| Request Management API | `Core/Data/CloudTableManager.cs` → all `Services/*Service.cs` (Table Storage) | Azure Table Storage (`weucmpazstorage`) | Tables: `MasterDataConfigurations`, `CalculationFormulas`, `CMPTemplateConfigurations`, `ParameterAreaData`, `AutoEmailContent`, `ExceptionLog`, etc. | Azure Storage SDK | Read/write master data, formulas, templates, parameters, logs |
| Request Management API | `Controllers/FileUploadController.cs`, `SatFileUploadController.cs` | Azure Blob Storage | Container: `cmp-files` (or equivalent) | Azure Storage SDK | Upload/download files attached to store requests |
| Request Management API | `Controllers/SendgridMailAppController.cs` → `Services/EmailContentService.cs` | SendGrid API | Table: `AutoEmailContent` (content source) | HTTP (SendGrid SDK) | Send email notifications triggered by request status changes |
| Site Assessment API | `InfraStructure/` → `Service/QuestionService.cs`, `AssessmentService.cs` | Cosmos DB (`CMPDBPROD`) | Containers: `QuestionResponse`, `Assessment` | Azure Cosmos SDK | Read/write questionnaire responses and site assessments |
| Site Assessment API | `CloudManager/` → `Controllers/FileUploadController.cs`, `UploadController.cs` | Azure Blob Storage | Container: SAT files | Azure Storage SDK | Upload/download files attached to site assessments |
| User Management API | `Controllers/MyDirectoryController.cs` → `Services/` | Microsoft Graph API (Azure AD) | Azure AD tenant directory | HTTP (Microsoft Graph SDK) | User directory lookup, group membership, profile data |
| Calculation Function | `Calculate.cs` → `Repositories/` | Cosmos DB (`CMPDBPROD`) | Container: `Requests` (read), `Calculations` (write) | Azure Cosmos SDK | Read pending request data; write calculation results back |
| Calculation Function | `Calculate.cs` → `Services/` | Azure Table Storage (`weucmpazstorage`) | Tables: `CalculationFormulas`, `ParameterAreaData`, `SplitShareData`, `StorageVolumeSpaceParams` | Azure Storage SDK | Read formula definitions and dimension parameters used in calculations |
| Calculation Function | `Calculate.cs` → `Repositories/` | Azure SQL (`cmpdev3`) | Table: `DimensioningData` | ADO.NET / EF Core | Read/write structured dimensioning output data |
| AutoArchive WebJob | `WebJobs/AutoArchiveStoreRequest/Program.cs` | Cosmos DB (`CMPDBPROD`) | Container: `Requests` | Azure Cosmos SDK | Read requests past retention threshold; update archive status flag |
| AutoArchive WebJob | `WebJobs/AutoArchiveStoreRequest/Program.cs` | Azure SQL (`cmpdev3`) | Tables: `Newstorerequest`, `StoreRequestsxStatus` | EF Core | Sync archive status into SQL for reporting queries |
| Archive Email Notification (Function / WebJob) | `AutoArchiveNotification.cs` / `WebJobs/ArchiveEmailNotification/Program.cs` → `Services/CosmosDbService.cs` | Cosmos DB (`CMPDBPROD`) | Container: `Requests` | Azure Cosmos SDK | Read newly archived requests to build notification payload |
| Archive Email Notification (Function / WebJob) | `AutoArchiveNotification.cs` / `WebJobs/ArchiveEmailNotification/Program.cs` | SendGrid API | Table: `AutoEmailContent` (content source, via Request Mgmt API) | HTTP (SendGrid SDK) | Send archive notification emails to request owners |

---

## Key Design Decisions

### Why no API-to-API calls?
Each API is deployed independently in its own Docker container. This avoids cascading failure — if the SAT API is down, the Request Management API continues to function. The SPA handles the aggregation in the browser.

### Why Cosmos DB as the shared store?
- The `Requests` container is the canonical record for a store request throughout its entire lifecycle — from creation (Request Management API) through calculation (Calculation Function) through archiving (WebJobs).
- Background jobs poll or are triggered based on the state of documents in Cosmos DB without needing to call an API.

### Why Azure Table Storage for master data?
Master data (formulas, templates, parameters) is read very frequently but written rarely. Table Storage provides low-cost, high-throughput key/value lookups that suit this access pattern better than Cosmos DB or SQL.

### Why both Cosmos DB and Azure SQL?
- Cosmos DB holds **document-oriented, schema-flexible** data (store requests, calculations, assessments) that varies in structure across project types.
- Azure SQL holds **relational, reporting-oriented** data (dimensioning output, status history, group access) that benefits from joins and structured queries.
