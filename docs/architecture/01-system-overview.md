# CMPDT — System Overview Architecture

## High-Level Component Map

| Layer | Technology | Location in Repo |
|---|---|---|
| Frontend SPA | Angular 9, TypeScript, MSAL | `MainUIApp/MainUIApp/ClientApp` |
| SPA Host / Shell | ASP.NET Core 3.x | `MainUIApp/MainUIApp` |
| Request Management API | ASP.NET Core, AutoMapper, EF Core | `RequestManagement/API/RequestApi` |
| Site Assessment API | ASP.NET Core, CosmosDB SDK, Blob | `SiteAssessmentAPI/API/SiteAssessmentToolApi` |
| User Management API | ASP.NET Core, Microsoft Graph | `UserManagement/API/API` |
| Background Functions | Azure Functions (.NET) | `Functions/Calculation`, `Functions/ArchiveEmailNotification` |
| Background WebJobs | Azure WebJobs (.NET) | `WebJobs/AutoArchiveStoreRequest`, `WebJobs/ArchiveEmailNotification` |
| DB Migrations | .NET Migration Tool | `SDTDBMigration/` |
| Data Migration Scripts | .NET | `SDTDataConnectivity/` |

---

## System Architecture Diagram

```mermaid
graph TB
    subgraph Browser["Browser (Client)"]
        Angular["Angular 9 SPA\n(MainUIApp/ClientApp)"]
    end

    subgraph AzureHosting["Azure App Services"]
        ShellHost["ASP.NET Core Shell\n(MainUIApp)"]
        RequestAPI["Request Management API\n(RequestManagement/API)"]
        SiteAssessAPI["Site Assessment API\n(SiteAssessmentAPI)"]
        UserMgmtAPI["User Management API\n(UserManagement/API)"]
    end

    subgraph BackgroundJobs["Background Processing"]
        CalcFunc["Azure Function: Calculation"]
        ArchiveFunc["Azure Function: ArchiveEmailNotification"]
        ArchiveWebJob["WebJob: AutoArchiveStoreRequest"]
        ArchiveEmailWebJob["WebJob: ArchiveEmailNotification"]
    end

    subgraph DataStores["Data Stores"]
        CosmosDB["Azure Cosmos DB\n(Requests, Questionnaire)"]
        AzureSQL["Azure SQL Database\n(cmpdev3 — relational data)"]
        TableStorage["Azure Table Storage\n(Master Data, Templates, Components)"]
        BlobStorage["Azure Blob Storage\n(File Uploads)"]
    end

    subgraph ExternalServices["External Services"]
        AzureAD["Azure Active Directory\n(MSAL Auth)"]
        Sendgrid["SendGrid\n(Email Notifications)"]
        AppInsights["Application Insights\n(Telemetry / Logging)"]
    end

    Angular -->|HTTPS| ShellHost
    ShellHost -->|Serves Angular SPA| Angular
    Angular -->|REST API calls| RequestAPI
    Angular -->|REST API calls| SiteAssessAPI
    Angular -->|REST API calls| UserMgmtAPI
    Angular -->|OAuth2 / MSAL| AzureAD

    RequestAPI --> CosmosDB
    RequestAPI --> AzureSQL
    RequestAPI --> TableStorage
    RequestAPI --> BlobStorage
    RequestAPI --> Sendgrid
    RequestAPI --> AppInsights

    SiteAssessAPI --> CosmosDB
    SiteAssessAPI --> BlobStorage
    SiteAssessAPI --> AppInsights

    UserMgmtAPI --> AzureAD

    CalcFunc --> AzureSQL
    CalcFunc --> TableStorage
    ArchiveFunc --> Sendgrid
    ArchiveWebJob --> AzureSQL
    ArchiveEmailWebJob --> Sendgrid
```

---

## Key Design Decisions

- **SPA-in-Shell pattern**: The Angular app is hosted inside an ASP.NET Core shell (`MainUIApp`). In development, Angular CLI dev server is spawned. In production, the pre-built `dist/` folder is served as static files.
- **Microservice-style APIs**: Three independent APIs (Request, SiteAssessment, UserManagement) each with their own solution, Docker file, and deployment pipeline.
- **Dual database strategy**: Relational data lives in **Azure SQL**, document/unstructured data (requests, questionnaires) lives in **Azure Cosmos DB**, and tabular master/config data lives in **Azure Table Storage**.
- **Event-driven background work**: Heavy operations (calculations, archive emails, auto-archiving) are offloaded to Azure Functions and WebJobs, keeping the APIs responsive.
- **Authentication**: Azure Active Directory (MSAL v2) is used throughout — enforced via `MsalGuard` in Angular and Bearer token validation in APIs.
