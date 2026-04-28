# CMPDT — Backend Architecture

## Overview

The backend is split into **three independent ASP.NET Core APIs** plus **Azure Functions** and **WebJobs** for background processing. Each API has its own solution file, Dockerfile, and CI/CD pipeline entry.

---

## API 1 — Request Management API

**Location:** `RequestManagement/API/RequestApi/`
**Responsibility:** Core business logic — store requests, CMP templates, calculations, master data, file uploads, email.

### Internal Architecture

```mermaid
graph TB
    subgraph RequestAPI["Request Management API"]
        subgraph Controllers["Controllers"]
            NewStore["NewStoreRequestsController\n(CRUD for store requests)"]
            SDTReq["SDTRequestsController\n(SDT-specific requests)"]
            CMPTemplate["CMPTemplateController\n(CMP template CRUD)"]
            Calc["CalculationController\n(trigger calculations)"]
            CalcField["CalculatedFieldController"]
            MasterData["MasterDataController\n(lookup/reference data)"]
            Admin["AdminController\n(admin ops)"]
            FileUp["FileUploadController\n(blob uploads)"]
            Email["SendgridMailAppController\n(email send)"]
            Insights["CMPDTInsightsController\n(reporting)"]
            DimReport["CMPDimensionReportController"]
            ExcelInsights["CMPDTInsightsController"]
            StSteps["StepActionAdminController"]
            GroupAcc["GroupAccessesController"]
            DownRelease["DowntimeReleaseController"]
            FoodSol["FoodSolutionController"]
            CustMtg["CustomerMeetingPointsController"]
            ReqCountry["RequestorCountryMappingController"]
            StoreStatus["StoreRequestStatusController"]
            ParamArea["ParameterAreaController"]
            ProjTypes["ProjectTypesController"]
            StRtsSim["StRtsSimulationController"]
        end

        subgraph ServiceLayer["Service Layer"]
            MasterDataSvc["MasterDataService\n→ Azure Table Storage"]
            CMPTemplateSvc["CMPTemplateService\n→ Azure Table Storage"]
            ComponentsSvc["ComponentsService\n→ Azure Table Storage"]
            CalcFormulaSvc["CalculationFormulaService\n→ Azure Table Storage"]
            CosmosReqSvc["Cosmos Request Service\n→ Azure Cosmos DB"]
            SQLRepo["EF Core / SQL Repositories\n→ Azure SQL DB"]
            BlobSvc["Blob Upload Service\n→ Azure Blob Storage"]
            SendgridSvc["Sendgrid Mail Service\n→ SendGrid API"]
        end

        AutoMapper["AutoMapper\n(DTO ↔ Model mapping)"]
        AppInsights1["Application Insights"]
    end

    Controllers --> ServiceLayer
    ServiceLayer --> AutoMapper
```

### Controllers → Endpoints Summary

| Controller | Key Endpoints |
|---|---|
| `NewStoreRequestsController` | GET/POST/PUT store requests, status transitions |
| `SDTRequestsController` | SDT request lifecycle |
| `CMPTemplateController` | Template CRUD |
| `CalculationController` | Trigger/retrieve calculations |
| `MasterDataController` | Reference data (countries, areas, types) |
| `FileUploadController` | Upload files to Blob Storage |
| `SendgridMailAppController` | Send notification emails |
| `CMPDTInsightsController` | Aggregated insights/reporting data |
| `AdminController` | Admin-level configuration |
| `StepActionAdminController` | Workflow step/action config |
| `GroupAccessesController` | Group-based permissions |

---

## API 2 — Site Assessment API (SAT)

**Location:** `SiteAssessmentAPI/API/SiteAssessmentToolApi/SiteAssessmentToolApi/`
**Responsibility:** Site Assessment Tool — questionnaires, assessments, question management.

```mermaid
graph TB
    subgraph SiteAssessAPI["Site Assessment API"]
        subgraph Controllers["Controllers"]
            Assess["AssessmentController\n(assessment lifecycle)"]
            Question["QuestionarieController\n(questionnaire CRUD)"]
            QuestionAdmin["QuestionnaireAdminController\n(admin management)"]
            SiteDetails["SiteDetailsController\n(site info)"]
            RespOpts["ResponseOptionsController\n(answer options)"]
            FileUp["FileUploadController / UploadController\n(file handling)"]
        end

        subgraph Services["Services"]
            QuestionSvc["QuestionService\n→ Azure Cosmos DB"]
            BlobSvc["Blob Storage Service\n→ Azure Blob Storage"]
            CloudMgr["CloudManager\n(Azure storage abstraction)"]
        end

        AutoMapper2["AutoMapper"]
        AppInsights2["Application Insights"]
    end

    Controllers --> Services
```

---

## API 3 — User Management API

**Location:** `UserManagement/API/API/`
**Responsibility:** User directory lookups and exception logging via Microsoft Graph.

```mermaid
graph TB
    subgraph UserMgmtAPI["User Management API"]
        subgraph Controllers["Controllers"]
            Directory["MyDirectoryController\n(user directory search)"]
            ExcLog["ExceptionLogController\n(exception recording)"]
        end

        subgraph Integrations["Integrations"]
            GraphAPI["Microsoft Graph API\n(Azure AD user data)"]
            SQLLog["Azure SQL\n(exception logs)"]
        end
    end

    Directory --> GraphAPI
    ExcLog --> SQLLog
```

---

## Background Processing

```mermaid
graph TB
    subgraph Functions["Azure Functions"]
        CalcFunc["Calculation Function\n(Functions/Calculation)\n→ Triggered on demand or timer\n→ Reads/writes Azure SQL + Table Storage"]
        ArchEmailFunc["ArchiveEmailNotification Function\n(Functions/ArchiveEmailNotification)\n→ Sends archive notification emails via SendGrid"]
    end

    subgraph WebJobs["Azure WebJobs"]
        AutoArchive["AutoArchiveStoreRequest WebJob\n(WebJobs/AutoArchiveStoreRequest)\n→ Scheduled: auto-archives old requests in Azure SQL"]
        ArchEmailJob["ArchiveEmailNotification WebJob\n(WebJobs/ArchiveEmailNotification)\n→ Sends archive emails via SendGrid"]
    end
```

---

## Shared Patterns Across All APIs

| Pattern | Implementation |
|---|---|
| **DTO Mapping** | AutoMapper (`AutoMapping.cs`) |
| **Dependency Injection** | ASP.NET Core built-in DI (`Startup.ConfigureServices`) |
| **CORS** | Configured per-API in `Startup.cs` |
| **Swagger / OpenAPI** | Enabled on all APIs (`/swagger`) |
| **Exception Handling** | Global middleware + `ExceptionLogController` |
| **Configuration** | `appsettings.json` + Azure Key Vault references (env-specific keys) |
| **Containerisation** | Each API has its own `Dockerfile` |
| **CI/CD** | `azure-pipelines.yml` + `azure-pipeline-UI.yml` |
| **Telemetry** | Application Insights SDK (`AddApplicationInsightsTelemetry()`) |
