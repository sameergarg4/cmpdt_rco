# CMPDT — Data Architecture & Database Connections

## Core Data Concepts: Requests vs SDT Requests vs Calculations

Three primary data entities exist in the system. They are often confused but serve very different purposes:

| Concept | What it is | Source System | Storage | Lifecycle |
|---|---|---|---|---|
| **Request** | An active CMPDT customer meeting point dimensioning request created by users in the current system. The primary working entity. | CMPDT (current) | `Requests` Cosmos container + `Newstorerequest` (Azure SQL) | Full lifecycle: Draft → In Progress → Submitted → Approved → Archived. **High** update frequency. |
| **SDT Request** | A *legacy* store dimensioning request migrated from the predecessor **SDT** (Store Dimensioning Tool) system. Read‑mostly historical data kept for reference. | SDT (legacy) | `SDTRequests` Cosmos container (separate Cosmos endpoint in non‑prod) | Migrated once via `SDTDBMigration` tool. Mostly read; not edited like a CMPDT Request. |
| **Calculation** | The *computed output* of dimensioning formulas applied to a Request. Not a request itself — it is a cached result. | Derived (computed) | `Calculations` Cosmos container (`OutputCache` documents) + `CalculationFormulas` (Azure Table Storage) + `DimensioningData` (Azure SQL) | Written when a calculation is triggered; invalidated/rewritten when underlying request data changes. Powers CMP Simulation. |

### Key distinctions

- **Requests** are *input* data (what the user is dimensioning). **Calculations** are *output* data (what the formulas produce from that input).
- **Requests** belong to the current CMPDT system. **SDT Requests** belong to the legacy SDT system; they exist purely so historical store dimensioning records remain queryable.
- **Requests** and **SDT Requests** have different data models, different controllers (`NewStoreRequestsController` vs `SDTRequestsController`), and even different Cosmos endpoints in non‑prod.
- **Calculations** are cached via `CacheService` so expensive formula evaluations don't have to be re‑run for unchanged inputs.

---

## Consolidated Data Inventory — Input vs Output, Location, Frequency, Use Case

The table below lists **every data source in the system**, classifies it as **Input** (data fed into the system / read by logic) or **Output** (data produced by the system), and shows where it lives, how often it changes, and where it is used.

| # | Data Source | I/O | Resides In | Storage Service | Update Frequency | Use Case / Where It's Used |
|---|---|---|---|---|---|---|
| 1 | **CMPDT Request (document)** | Input | `Requests` container | Azure Cosmos DB (`CMPDBPROD`) | High | Primary user-created dimensioning request. Read/written by `NewStoreRequestsController`, `CommentService`, AutoArchive WebJob. Drives the entire dimensioning workflow. |
| 2 | **CMPDT Request (relational metadata)** | Input | `Newstorerequest` table | Azure SQL (`cmpdev3`) | High | Relational companion to the Cosmos request — stores request ID, status link, joins for reporting. Used by `NewStoreRequestsController`, AutoArchive WebJob. |
| 3 | **Request Status History** | Input | `StoreRequestsxStatus`, `Statuses` | Azure SQL | High / Low | Tracks every status transition. Used by status controllers and audit/reporting flows. |
| 4 | **Request Area Details** | Input | `StorerequestxAreadetails` | Azure SQL | Medium | m² breakdown by zone/area. Feeds calculation inputs. |
| 5 | **Request Dynamic Fields** | Input | `StorerequestxDynamicfields` | Azure SQL | Medium | Form values captured per request. Read by calculation flow. |
| 6 | **User Comments** | Input | `Requests` container (nested) | Azure Cosmos DB | Medium | Collaboration on a request. Used by `CommentService`. |
| 7 | **SDT Request (legacy)** | Input (read‑only) | `SDTRequests` container | Azure Cosmos DB (separate endpoint in non‑prod) | Low (migration only) | Legacy historical store dimensioning records. Read by `SDTRequestsController`; written only by `SDTDBMigration` tool. |
| 8 | **User-Uploaded Files** | Input | `user-files` container | Azure Blob Storage (`weucmpazstorage`) | Low–Medium | Attachments for a request. Tracked via `StoreRequestxUploadedFiles` (SQL) and `FileUploadController`. |
| 9 | **SAT User Files** | Input | `sat-user-files` container | Azure Blob Storage (`weucmpstorageprodsat`) | Low–Medium | File uploads for Site Assessment. Used by Site Assessment API. |
| 10 | **SAT Question Bank** | Input | `QuestionResponse` container | Azure Cosmos DB | Low | Question definitions edited by SAT Admins. Read by `QuestionarieController`. |
| 11 | **Calculation Formulas** | Input | `CalculationFormulas` table | Azure Table Storage | Low | Formulas that drive dimensioning. Read by `CalculationController` and Calculation Azure Function. |
| 12 | **Calculated Field Definitions** | Input | `CalculatedFieldData` table | Azure Table Storage | Low | Definitions of calculated/StRtS fields. Used by `CalculatedFieldController`, `CalculationController`. |
| 13 | **Parameter Area Data** | Input | `ParameterAreaData` table | Azure Table Storage | Low–Medium | Region/area-scoped parameters used as calculation inputs. |
| 14 | **Split / Share Data** | Input | `SplitShareData` table | Azure Table Storage | Low | Split & share % values consumed by formulas. |
| 15 | **Storage Volume / Space Params** | Input | `StorageVolumeSpaceParams`, `NewStorageVolumeSpaceParams` | Azure Table Storage | Low | Volume/space params used in dimensioning logic. |
| 16 | **Component Percentages** | Input | `MTComponentSubComponentPerecentage` | Azure Table Storage | Low | Component / sub-component breakdowns used in calculations. Managed via `AdminController`. |
| 17 | **CMP Templates** | Input | `CMPTemplateConfigurations` table | Azure Table Storage | Low | CMP form structure, archive duration, notification duration per CMP type. Used by `CMPTemplateController`, `NewStoreRequestsController`. |
| 18 | **Master Data (countries, cities, areas)** | Input | `MasterDataConfigurations`, `CountryCityData` | Azure Table Storage | Low | Reference/lookup data across the app. Used by `MasterDataController`, `NewStoreRequestsController`. |
| 19 | **Customer Meeting Point Types** | Input | `CustomerMeetingPoints` table | Azure SQL | Low | CMP type reference (Full Store, Planning Studio, etc.). |
| 20 | **Project Types** | Input | `ProjectType` table | Azure SQL | Low | Project type reference (New Store, Rebuild, Extension). |
| 21 | **Requestor → Country Mapping** | Input | `RequestorxCountry` | Azure SQL | Low | Authorisation rule: which countries a requestor can submit for. |
| 22 | **Group Access Rules** | Input | `GroupAccess` table | Azure SQL | Low | Azure AD group → feature/request access mapping. |
| 23 | **Workflow Step / Action Config** | Input | `StepAction` table | Azure Table Storage | Low | Workflow stage definitions. Used by `StepActionAdminController`, `NewStoreRequestsController`. |
| 24 | **Email Templates** | Input | `AutoEmailContent` table | Azure Table Storage | Low | Body templates for automated notifications. Used by `SendgridMailAppController`. |
| 25 | **Component Help Text** | Input | `ComponentHelptext` table | Azure Table Storage | Low | Tooltip / help text shown in CMP form UI. |
| 26 | **Food Solution Range** | Input | `FoodSolutionRange` table | Azure Table Storage | Low | Food/restaurant dimensioning config. |
| 27 | **StRtS Simulation Config** | Input | `StRtsSimulation` table | Azure Table Storage | Low–Medium | Store‑Request‑to‑Store simulation parameters. |
| 28 | **Display Columns Config** | Input | `DisplayColumns` table | Azure SQL | Low | Configures dimension report columns. |
| 29 | **Downtime / Release Config** | Input | `DowntimeLog` table | Azure Table Storage | Low | Planned maintenance windows shown in UI. |
| 30 | **Calculation Output (cache)** | **Output** | `Calculations` container (`OutputCache` docs) | Azure Cosmos DB | Medium | Cached calculation results keyed by request ID. Written by Calculation Function / `CalculationController`; reused by CMP Simulation. |
| 31 | **Dimensioning Data (final results)** | **Output** | `DimensioningData` table | Azure SQL | Medium | Detailed m² results per component. Used by dimension report and `CMPDataMigration` tool. |
| 32 | **SAT Assessment Records** | **Output** | `Assessment` container | Azure Cosmos DB | Medium | Completed site assessment outcomes. Written by `AssessmentController`, `SiteDetailsController`. |
| 33 | **SAT Questionnaire Responses** | **Output** | `QuestionResponse` container | Azure Cosmos DB | Low–Medium | Assessor answers to questionnaire. Written by `QuestionarieController`. |
| 34 | **Uploaded File Metadata** | **Output** | `StoreRequestxUploadedFiles` | Azure SQL | Low–Medium | Bookkeeping of files uploaded to Blob Storage (name, URL, request link). |
| 35 | **Exception Logs (API)** | **Output** | `ExceptionLog` table | Azure Table Storage | High | Application errors from Request Management API. Used by `ExceptionLogController` for diagnostics. |
| 36 | **Exception Logs (DB)** | **Output** | `ExceptionLogs` table | Azure SQL | High | Errors captured by User Management API. |
| 37 | **RU Consumption Logs** | **Output** | `RUConsumptionLog` table | Azure Table Storage | High | Cosmos DB Request Unit telemetry for performance monitoring. |
| 38 | **Application Telemetry** | **Output** | Application Insights | Azure Monitor | High (continuous) | Logs, traces, metrics from all APIs/Functions/WebJobs. |
| 39 | **Outbound Emails** | **Output** | SendGrid (external) | SendGrid | Event-driven | Notifications on status change, archive warnings, etc. Sent by Request API, ArchiveEmail Function, ArchiveEmail WebJob. |

### Reading the I/O column

- **Input** = data the system reads or that drives behaviour (user inputs, master/reference data, formulas, configs, legacy migrated data).
- **Output** = data the system produces (calculation results, assessment outcomes, logs, telemetry, emails).

Some sources blur the line — e.g. `QuestionResponse` holds both the question bank (Input) and submitted answers (Output). These are flagged on separate rows where appropriate.

---

## Data Source Relationship Diagram

The diagram below shows how the data sources listed above are **connected to each other** — which inputs feed which outputs, and which entities reference which. This is a *data‑centric* view (no API/service boxes), focused purely on relationships between the stores themselves.

```mermaid
graph LR
    classDef input fill:#E3F2FD,stroke:#1565C0,color:#0D47A1
    classDef output fill:#FFF3E0,stroke:#E65100,color:#BF360C
    classDef config fill:#F3E5F5,stroke:#6A1B9A,color:#4A148C
    classDef legacy fill:#ECEFF1,stroke:#546E7A,color:#263238

    %% ---------- Inputs: User Request Data ----------
    subgraph ReqData["CMPDT Request (Input)"]
        ReqDoc["Cosmos: Requests<br/>(request document + comments)"]:::input
        ReqSql["SQL: Newstorerequest<br/>(relational metadata)"]:::input
        AreaDet["SQL: StorerequestxAreadetails"]:::input
        DynFld["SQL: StorerequestxDynamicfields"]:::input
        StatusHist["SQL: StoreRequestsxStatus"]:::input
        UploadMeta["SQL: StoreRequestxUploadedFiles"]:::output
        UserFilesBlob["Blob: user-files"]:::input
    end

    %% ---------- Inputs: Reference / Master Data ----------
    subgraph RefData["Reference & Master Data (Config)"]
        MasterCfg["Table: MasterDataConfigurations<br/>+ CountryCityData"]:::config
        CMPType["SQL: CustomerMeetingPoints"]:::config
        ProjType["SQL: ProjectType"]:::config
        StatusLkp["SQL: Statuses"]:::config
        ReqCountry["SQL: RequestorxCountry"]:::config
        GroupAcc["SQL: GroupAccess"]:::config
        DispCol["SQL: DisplayColumns"]:::config
        Tmpl["Table: CMPTemplateConfigurations"]:::config
        Help["Table: ComponentHelptext"]:::config
        Step["Table: StepAction"]:::config
        EmailTmpl["Table: AutoEmailContent"]:::config
        Downtime["Table: DowntimeLog"]:::config
    end

    %% ---------- Inputs: Calculation Recipe ----------
    subgraph CalcRecipe["Calculation Recipe (Input — Formulas & Params)"]
        Formulas["Table: CalculationFormulas"]:::config
        CalcField["Table: CalculatedFieldData"]:::config
        ParamArea["Table: ParameterAreaData"]:::config
        Split["Table: SplitShareData"]:::config
        VolSpace["Table: StorageVolumeSpaceParams<br/>+ NewStorageVolumeSpaceParams"]:::config
        Comp["Table: MTComponentSubComponentPerecentage"]:::config
        Food["Table: FoodSolutionRange"]:::config
        StRtS["Table: StRtsSimulation"]:::config
    end

    %% ---------- Outputs: Calculation Results ----------
    subgraph CalcOut["Calculation Results (Output)"]
        OutCache["Cosmos: Calculations<br/>(OutputCache)"]:::output
        DimData["SQL: DimensioningData"]:::output
    end

    %% ---------- Site Assessment ----------
    subgraph SAT["Site Assessment"]
        QBank["Cosmos: QuestionResponse<br/>(question bank — Input)"]:::input
        QResp["Cosmos: QuestionResponse<br/>(responses — Output)"]:::output
        Assess["Cosmos: Assessment<br/>(Output)"]:::output
        SatBlob["Blob: sat-user-files"]:::input
    end

    %% ---------- Legacy ----------
    subgraph Legacy["Legacy SDT"]
        SDT["Cosmos: SDTRequests"]:::legacy
    end

    %% ---------- Observability ----------
    subgraph Obs["Logs & Telemetry (Output)"]
        ExLogTbl["Table: ExceptionLog"]:::output
        ExLogSql["SQL: ExceptionLogs"]:::output
        RU["Table: RUConsumptionLog"]:::output
        AI["Application Insights"]:::output
        Email["SendGrid (emails)"]:::output
    end

    %% ---------- Relationships: Request structure ----------
    ReqDoc -. "1:1 by request ID" .-> ReqSql
    ReqSql --> StatusHist
    StatusHist --> StatusLkp
    ReqSql --> AreaDet
    ReqSql --> DynFld
    ReqSql --> UploadMeta
    UploadMeta -- "URL points to" --> UserFilesBlob
    ReqSql --> CMPType
    ReqSql --> ProjType
    ReqDoc --> MasterCfg
    ReqDoc --> Tmpl
    Tmpl --> Help
    Tmpl --> Comp

    %% ---------- Relationships: Authorisation ----------
    ReqCountry -. "filters who can see" .-> ReqDoc
    GroupAcc -. "AAD group → access" .-> ReqDoc

    %% ---------- Relationships: Calculation pipeline ----------
    ReqDoc -- "inputs" --> OutCache
    AreaDet -- "inputs" --> OutCache
    DynFld -- "inputs" --> OutCache
    Formulas -- "recipe" --> OutCache
    CalcField --> OutCache
    ParamArea --> OutCache
    Split --> OutCache
    VolSpace --> OutCache
    Comp --> OutCache
    Food --> OutCache
    StRtS --> OutCache
    OutCache -- "finalised → " --> DimData
    DimData --> DispCol

    %% ---------- Relationships: SAT ----------
    QBank -- "answered into" --> QResp
    QResp --> Assess
    Assess -- "attaches" --> SatBlob

    %% ---------- Relationships: Workflow / notifications ----------
    Step -. "drives" .-> StatusHist
    StatusHist -- "triggers" --> Email
    EmailTmpl --> Email
    Downtime -. "shown in UI banner" .-> ReqDoc

    %% ---------- Legacy bridge ----------
    SDT -. "read-only ref<br/>(separate endpoint)" .-> ReqDoc

    %% ---------- Observability ----------
    ReqDoc -. logs .-> ExLogTbl
    ReqDoc -. logs .-> RU
    ReqDoc -. telemetry .-> AI
```

**Legend**

- 🔵 Blue = **Input** data (user-supplied or driving inputs)
- 🟣 Purple = **Configuration / Reference / Master / Recipe** data (admin-managed inputs)
- 🟠 Orange = **Output** data (produced by the system)
- ⚪ Grey = **Legacy** data (read-mostly, migrated)
- Solid arrow `-->` = **direct data relationship / foreign key / lookup**
- Dashed arrow `-.->`= **logical/derived/cross-cutting relationship** (e.g. authorisation, telemetry, soft references)

### How to read this

1. **Request structure** (top-left): A CMPDT request exists as a *pair* — a Cosmos document (`Requests`) and a SQL row (`Newstorerequest`) with the same request ID. SQL hangs reference data (status, area details, dynamic fields, file metadata) off `Newstorerequest`.
2. **Calculation pipeline** (centre): Request inputs **plus** the recipe data (formulas, params, splits, components) are fed into the **Calculation Function**, which writes the result into the Cosmos `Calculations` container (cache) and finalised values into `DimensioningData` (SQL).
3. **Site Assessment** (right): The `QuestionResponse` container plays a dual role — question bank (Input) and submitted responses (Output). Completed assessments live in `Assessment` and may attach files in the `sat-user-files` blob container.
4. **Observability**: All write paths emit to `ExceptionLog`, `RUConsumptionLog`, and Application Insights. Status changes trigger SendGrid emails using templates from `AutoEmailContent`.
5. **Legacy SDT**: `SDTRequests` is connected only as a *read-only reference*; new CMPDT requests do not write to it.

---

## Data Store Summary

| Store | Azure Service | Used By | Purpose |
|---|---|---|---|
| **Azure SQL** | Azure SQL Database (`cmpdev3`) | RequestManagement API, WebJobs, CalcFunction | Relational data — store requests, calculations, user logs, statuses |
| **Azure Cosmos DB** | Cosmos DB (`CMPDBPROD`) | RequestManagement API, SiteAssessment API | Document store — CMP requests, SAT questionnaires, assessment responses |
| **Azure Table Storage** | Storage Account (`weucmpazstorage`) | RequestManagement API | Master/config data — CMP templates, components, calculation formulas, parameters |
| **Azure Blob Storage** | Storage Account (`weucmpazstorage` + `weucmpstorageprodsat`) | RequestManagement API, SiteAssessment API | Binary file uploads — user files and SAT files |

---

## Data Store Connection Diagram

```mermaid
graph LR
    subgraph APIs["Backend APIs"]
        ReqAPI["Request Management API"]
        SiteAPI["Site Assessment API"]
        UserAPI["User Management API"]
        CalcFn["Calculation Function"]
        WebJob["AutoArchive WebJob"]
    end

    subgraph SQL["Azure SQL Database\n(cmpdev3)"]
        StoreReq["StoreRequests table"]
        Calculations["Calculations table"]
        ExcLogs["ExceptionLogs table"]
        StatusTbl["RequestStatuses table"]
    end

    subgraph Cosmos["Azure Cosmos DB\n(CMPDBPROD)"]
        ReqContainer["Requests container"]
        SDTContainer["SDTRequests container"]
        CalcContainer["Calculations container"]
        QuestionsCont["QuestionResponse container"]
        AssessContainer["Assessment container"]
    end

    subgraph TableStore["Azure Table Storage"]
        MasterDataTbl["MasterData tables"]
        CMPTemplateTbl["CMPTemplate tables"]
        ComponentsTbl["Components tables"]
        CalcFormulaTbl["CalculationFormula tables"]
    end

    subgraph BlobStore["Azure Blob Storage"]
        UserFiles["user-files container"]
        SATFiles["sat-user-files container"]
    end

    ReqAPI --> SQL
    ReqAPI --> Cosmos
    ReqAPI --> TableStore
    ReqAPI --> BlobStore

    SiteAPI --> QuestionsCont
    SiteAPI --> AssessContainer
    SiteAPI --> SATFiles

    UserAPI --> ExcLogs

    CalcFn --> CalcContainer
    CalcFn --> SQL
    CalcFn --> TableStore

    WebJob --> ReqContainer
    WebJob --> SQL
```

---

## Cosmos DB Containers (in `CMPDBPROD`)

**Cosmos DB Account:** `cosmos-weu-cmp.documents.azure.com`
**Database Name:** `CMPDBPROD`

| # | Container Name | Cosmos DB | Partition Key | Used By | Service Class | Documents Stored | Update Frequency |
|---|---|---|---|---|---|---|---|
| 1 | `Requests` | `CMPDBPROD` | `PartitionKey` | RequestManagement API (`NewStoreRequestsController`, `SDTRequestsController`, `CommentService`), ArchiveEmail WebJob, AutoArchive WebJob, CMPDataMigration tool | `CosmosCmpContext` (EF Core Cosmos provider), `CommentService` | CMP store request documents (all fields of a dimensioning request) + `UserComments` documents nested under the same container | **High** — updated on every user action: create, edit, status change, comment. WebJobs query it nightly. |
| 2 | `SDTRequests` | `CMPDBPROD` | `PartitionKey` | RequestManagement API (`SDTRequestsController`), SDTDBMigration tool | `CosmosCmpContext` via `SDTCosmosDb` config section | Legacy SDT (Store Dimensioning Tool) request documents migrated from the predecessor system | **Low** — read-mostly. Only written during historical data migrations via `SDTDBMigration` tool. |
| 3 | `Calculations` | `CMPDBPROD` | `id` (request ID) | RequestManagement API (`CalculationController`), Calculation Azure Function | `CacheService` (`ICacheService`) | `OutputCache` documents: cached calculation results keyed by request ID | **Medium** — written every time a calculation is triggered; deleted/invalidated when request data changes. |
| 4 | `QuestionResponse` | `CMPDBPROD` | `partitionKey` | SiteAssessment API (`QuestionarieController`, `QuestionnaireAdminController`) | `QuestionService` | SAT questionnaire question bank and user response records. Config key: `CosmosQuestionsContainerKey` | **Low–Medium** — question bank updated by SAT Admins; responses written when assessors submit answers. |
| 5 | `Assessment` | `CMPDBPROD` | `partitionKey` | SiteAssessment API (`AssessmentController`, `SiteDetailsController`) | Assessment service | Completed site assessment records (site details, evaluation outcome). Config key: `CosmosAssessmentContainerKey` | **Medium** — written when a site assessment is created or updated during the site evaluation phase. |

> **Note:** SDT Requests use a separate endpoint config (`SDTCosmosDb` section pointing to `cosmos-weu-cmp-dev.documents.azure.com` in non-prod) while all other containers share the primary `CosmosDb` config section (`cosmos-weu-cmp.documents.azure.com`).

---

## Azure SQL Database (`cmpdev3`)

**Server:** `weucmpdev.database.windows.net`
**Database:** `cmpdev3`
**ORM:** Entity Framework Core (`CmpContext`, `DimensionSqlDbContext`)

| # | Table Name | EF DbSet | Used By | Description | Update Frequency |
|---|---|---|---|---|---|
| 1 | `Newstorerequest` | `NewStoreRequest` | `NewStoreRequestsController`, AutoArchive WebJob | Core relational record for each store dimensioning request — stores request ID, metadata and status link. Companion to the Cosmos `Requests` document. | **High** — created for every new request, updated on status transitions. |
| 2 | `StoreRequestsxStatus` | `StoreRequestsxStatus` | `NewStoreRequestsController`, `StoreRequestStatusController` | Junction table linking store requests to their status history (many-to-many). Tracks every status change event. | **High** — appended on every status change. |
| 3 | `StorerequestxAreadetails` | `StorerequestxAreadetails` | `NewStoreRequestsController` | Stores area detail rows (m² breakdown by zone/area) associated with a request. | **Medium** — updated when area data is submitted or edited. |
| 4 | `StorerequestxDynamicfields` | `StorerequestxDynamicfields` | `NewStoreRequestsController` | Stores dynamic field values captured in the dimensioning form for a request. | **Medium** — updated when form data changes. |
| 5 | `StoreRequestxUploadedFiles` | `StoreRequestxUploadedFiles` | `FileUploadController` | Tracks metadata of files uploaded to Blob Storage (name, URL, request link). | **Low–Medium** — written on each file upload. |
| 6 | `Statuses` | `Statuses` | `StoreRequestStatusController`, `MasterDataController` | Lookup table of all valid request statuses (e.g. In Progress, Handed Over, As-Built). | **Low** — admin-managed, rarely changes. |
| 7 | `CustomerMeetingPoints` | `CustomerMeetingPoints` | `NewStoreRequestsController`, `MasterDataController` | Reference table of CMP types (e.g. Full Store, Planning Studio). | **Low** — admin-managed. |
| 8 | `ProjectType` | `ProjectType` | `NewStoreRequestsController`, `MasterDataController` | Reference table of project types (e.g. New Store, Rebuild, Extension). | **Low** — admin-managed. |
| 9 | `RequestorxCountry` | `RequestorxCountry` | `RequestorCountryMappingController` | Maps requestor users to the countries they are allowed to submit requests for. | **Low** — admin-managed. |
| 10 | `GroupAccess` | `GroupAccess` | `GroupAccessesController` | Controls which Azure AD groups have access to which requests/features. | **Low** — admin-managed. |
| 11 | `DimensioningData` | `DimensioningData` | `DimensionSqlDbContext`, CMPDataMigration tool | Stores detailed dimensioning output data (m² results per component). Used also by the dimension report. | **Medium** — written when calculations are finalised. |
| 12 | `DisplayColumns` | `DisplayColumns` | `DimensionSqlDbContext` | Configuration for which columns to display in the dimension report. | **Low** — admin-managed. |

---

## Azure Table Storage (`weucmpazstorage`)

**Storage Account:** `weucmpazstorage`
**Access pattern:** All tables accessed via `CloudTableManager` abstraction

| # | Table Name | Service Class | Used By | Description | Update Frequency |
|---|---|---|---|---|---|
| 1 | `MasterDataConfigurations` | `MasterDataService` | `MasterDataController`, `NewStoreRequestsController`, `CMPTemplateController`, `CalculationController` | Core reference/lookup data — countries, cities, areas, and other master configuration values used across the app. | **Low** — updated by admins via Master Data pages. |
| 2 | `CMPTemplateConfigurations` | `CMPTemplateService` | `CMPTemplateController`, `CalculationController`, `NewStoreRequestsController` | CMP form template definitions — structure, fields, archive duration, notification duration per CMP type. | **Low** — updated by admins when template configuration changes. |
| 3 | `CalculationFormulas` | `CalculationFormulaService` | `CalculationController`, Calculation Azure Function | Stores the formulas used to compute dimensioning outputs (m² per component). | **Low** — updated by admins when calculation logic changes. |
| 4 | `CalculatedFieldData` | `CalculatedFieldService` | `CalculatedFieldController`, `CalculationController` | Definitions of calculated fields and whether they are StRtS-type fields. | **Low** — admin-managed. |
| 5 | `ParameterAreaData` | `ParameterAreaService` | `ParameterAreaController`, `CalculationController` | Parameter values scoped by area/region used as inputs to calculations. | **Low–Medium** — updated when regional parameters change. |
| 6 | `SplitShareData` | `SplitShareDataService` | `ParameterAreaController`, `CalculationController` | Split and share percentage data used in calculation formulas. | **Low** — admin-managed. |
| 7 | `StorageVolumeSpaceParams` | `StorageVolumeSpaceService` | `ParameterAreaController`, `CalculationController` | Storage volume and space parameters used in calculation logic. | **Low** — admin-managed. |
| 8 | `NewStorageVolumeSpaceParams` | `NewStorageVolumeSpaceService` | `ParameterAreaController`, `CalculationController` | Updated/newer set of storage volume space parameters (parallel to `StorageVolumeSpaceParams`). | **Low** — admin-managed. |
| 9 | `MTComponentSubComponentPerecentage` | `ComponentsService` | `AdminController` | Stores component and sub-component percentage breakdowns used in dimensioning. | **Low** — admin-managed. |
| 10 | `StepAction` | `StepActionAdminService` | `StepActionAdminController`, `NewStoreRequestsController`, `SendgridMailAppController` | Workflow step and action configurations defining the dimensioning process stages. | **Low** — updated when workflow process changes. |
| 11 | `CountryCityData` | `MasterDataService` | `NewStoreRequestsController`, `RequestorCountryMappingController` | Country and city reference data for store location selection. | **Low** — admin-managed. |
| 12 | `AutoEmailContent` | `EmailContentService` | `EmailContentController`, `SendgridMailAppController` | Email body templates used for automated notifications. | **Low** — updated when email content changes. |
| 13 | `ComponentHelptext` | `ComponentHelpTextService` | `CMPTemplateController` | Help text shown alongside each CMP component in the form UI. | **Low** — admin-managed. |
| 14 | `ExceptionLog` | `ExceptionLogService` | `ExceptionLogController` | Application exception and error logs from the Request Management API. | **High** — written on every unhandled exception. |
| 15 | `RUConsumptionLog` | `RUConsumptionLogService` | `NewStoreRequestsController` | Logs Cosmos DB RU (Request Unit) consumption for performance monitoring. | **High** — written on every Cosmos DB operation. |
| 16 | `DowntimeLog` | `DowntimeReleaseService` | `DowntimeReleaseController` | Records of planned downtime and release windows. | **Low** — updated when maintenance is scheduled. |
| 17 | `FoodSolutionRange` | `FoodSolutionService` | `FoodSolutionController` | Food solution range configuration data for CMP food/restaurant dimensioning. | **Low** — admin-managed. |
| 18 | `StRtsSimulation` | `StRtsSimulationService` | `StRtsSimulationController` | Store Request to Store (StRtS) simulation data used in the simulation module. | **Low–Medium** — updated when simulation parameters change. |

---

## Data Flow — Request Creation

```mermaid
sequenceDiagram
    participant FE as Angular Frontend
    participant API as Request Management API
    participant SQL as Azure SQL
    participant Cosmos as Azure Cosmos DB
    participant Blob as Azure Blob Storage
    participant SG as SendGrid

    FE->>API: POST /NewStoreRequests (request payload)
    API->>Cosmos: Insert request document
    API->>SQL: Insert relational metadata / status record
    API-->>FE: 201 Created (request ID)

    FE->>API: POST /FileUpload (attach files)
    API->>Blob: Upload file to user-files container
    API-->>FE: File URL

    Note over API,SG: On status change
    API->>SG: Send notification email
```

---

## Data Flow — Calculation

```mermaid
sequenceDiagram
    participant FE as Angular Frontend
    participant API as Request Management API
    participant Calc as Calculation Function
    participant SQL as Azure SQL
    participant Table as Azure Table Storage

    FE->>API: POST /Calculation (request ID)
    API->>Calc: Invoke calculation function
    Calc->>Table: Read calculation formulas
    Calc->>SQL: Read request parameters
    Calc->>SQL: Write calculation results
    Calc-->>API: Calculation complete
    API-->>FE: Updated calculation data
```

---

## Data Flow — Site Assessment

```mermaid
sequenceDiagram
    participant FE as Angular Frontend
    participant SiteAPI as Site Assessment API
    participant Cosmos as Azure Cosmos DB
    participant Blob as Azure Blob Storage

    FE->>SiteAPI: GET /Questionnaire (load questions)
    SiteAPI->>Cosmos: Fetch questions from CosmosQuestions container
    SiteAPI-->>FE: Question list

    FE->>SiteAPI: POST /Assessment (submit answers)
    SiteAPI->>Cosmos: Save assessment responses
    SiteAPI-->>FE: Assessment saved

    FE->>SiteAPI: POST /FileUpload (attach SAT files)
    SiteAPI->>Blob: Upload to sat-user-files container
    SiteAPI-->>FE: File URL
```

---

## Configuration & Secret Management

Configuration keys in `appsettings.json` use **indirection** — the value stored is the name of a Key Vault / environment secret, not the actual credential. At runtime, Azure App Service resolves the actual value from the environment.

Example pattern (from `RequestApi/appsettings.json`):
```json
{
  "StorageConnection": "storageAccountCSPROD",
  "CosmosDbEndPoint": "PRODCosmosDbEndPoint",
  "CosmosDbKey": "PRODCosmosDbKey"
}
```
`storageAccountCSPROD`, `PRODCosmosDbEndPoint` etc. are **Azure App Service Application Settings** / Key Vault references resolved at deploy time.
