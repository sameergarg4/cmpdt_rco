# CMPDT — Glossary of Terminologies

## Systems & Products

| Term | Full Name | Description |
|---|---|---|
| **CMPDT** | Customer Meeting Point Dimensioning Tool | The main system. Successor of SDT. Supports IKEA's future customer meeting points and provides flexibility in the establishment process. |
| **SDT** | Store Dimensioning Tool | The predecessor of CMPDT. Used to dimension traditional IKEA stores. Legacy data migrated to `SDTRequests` Cosmos container. |
| **SAT** | Site Assessment Tool | Capability within CMPDT to assess different sites during the initial site evaluation phase. Has its own dedicated API (`SiteAssessmentAPI`). |
| **CMP Dimensions** | Customer Meeting Point Dimensions | A database/module that gathers the m² of as-built Customer Meeting Points. |

---

## Business Domain Terms

| Term | Description |
|---|---|
| **CMP** | Customer Meeting Point — an IKEA store format or touchpoint (e.g. full store, planning studio, pick-up point). Each request is associated with a CMP type. |
| **CMP Name** | The name given to a specific Customer Meeting Point instance in a request (stored as `CMPName` on request documents). |
| **Store Request / New Store Request** | A dimensioning request created for a new or existing CMP. The core entity of CMPDT, stored in the `Requests` Cosmos container. |
| **SDT Request** | A legacy store dimensioning request migrated from the old SDT system. Stored in the `SDTRequests` Cosmos container. |
| **Project Type** | The type/category of the IKEA project (e.g. new store, extension, rebuild). Associated with each request. |
| **Customer Meeting Points (on request)** | The specific CMP format tied to a request (e.g. Full Store, Planning Studio). Stored as a nested object on the request document. |
| **As-Built Figures** | A final status indicating the store has been built and actual m² figures have been recorded. |
| **Handed Over** | A request status meaning the project has been formally handed over. Requests in this status are excluded from archive warnings. |
| **Archive / isArchive** | Requests that are no longer active are marked as archived (`isArchive = true`). Auto-archiving happens via the `AutoArchiveStoreRequest` WebJob. |
| **Archive Duration** | Number of days of inactivity after which a request is auto-archived. Configured per CMP template. |
| **Notification Duration** | Number of days before archiving when a warning email is sent. Also configured per CMP template. |
| **Parent Request / ParentRequestId** | Requests can have a parent-child relationship. `ParentRequestId` links a child request to its parent. |
| **CMP Template** | A configurable form template that defines the structure, fields, and rules for a CMP dimensioning request. Stored in Azure Table Storage. |
| **CMP Component** | A building block / space component used in dimensioning a CMP (e.g. kitchen, showroom). Defined in Azure Table Storage. |
| **Calculation Formula** | A formula stored in Azure Table Storage used by the `CalculationController` and Calculation Azure Function to compute dimensioning outputs. |
| **Calculated Field** | A form field whose value is derived from a formula rather than entered manually. |
| **Output Cache** | Cached results of a calculation stored in the `Calculations` Cosmos container. Avoids re-running expensive calculations. |
| **Parameter Area** | Geographic or organisational grouping used to filter parameters and master data for a request. |
| **Master Data** | Reference/lookup data (countries, areas, types, etc.) stored in Azure Table Storage and served via `MasterDataController`. |
| **Dynamic Field** | A configurable form field whose presence or behaviour changes based on rules (managed via the Dynamic Fields admin page). |
| **Interim Field** | A field used in intermediate calculation steps, not a final output. |
| **Response Options** | The selectable answer choices for questionnaire questions in SAT (managed by `ResponseOptionsController`). |
| **Downtime Release** | A release or maintenance window record for tracking system downtime (managed via `DowntimeReleaseController`). |
| **Food Solution Range** | An IKEA-specific module for dimensioning food & restaurant solutions within a CMP. |
| **Parking Simulation** | A simulation feature for calculating parking space requirements for a CMP. |
| **CMP Simulation** | A simulation capability that models the dimensioning of a CMP. Uses `CacheService` to store results in the `Calculations` Cosmos container. |
| **StRtS Simulation** | Store Request to Store simulation — a simulation model stored in Azure Table Storage via `StRtsSimulationService`. |
| **Capacity Assessment** | A module for assessing the capacity requirements of a CMP. Accessible only to `Capacity Assessment User` role. |
| **Questionnaire** | A set of structured questions used in the Site Assessment Tool (SAT) to evaluate a site. Stored in the `QuestionResponse` Cosmos container. |
| **Assessment** | A completed site evaluation using the SAT questionnaire. Stored in the `Assessment` Cosmos container. |
| **Requestor Country Mapping** | Configuration that maps requestor users to allowed countries. |
| **Group Access** | Role-based access groups that control which users can see or edit certain requests. |
| **Organisation Mapping** | Maps organisational units or countries to users. |
| **Step / Step Action** | Workflow steps in the dimensioning process. Admins configure steps and actions via the `StepActionAdminController`. |

---

## Technical Terms

| Term | Description |
|---|---|
| **MSAL** | Microsoft Authentication Library — used for Azure AD OAuth2/OIDC authentication in the Angular frontend. |
| **MsalGuard** | Angular route guard that enforces authentication before allowing access to protected routes. |
| **Bearer Token / JWT** | JSON Web Token issued by Azure AD, attached to every API call as `Authorization: Bearer <token>`. |
| **Azure AD** | Azure Active Directory — the identity provider for all users and service principals in CMPDT. |
| **Microsoft Graph API** | Microsoft's API for querying Azure AD user and group data. Used by the User Management API. |
| **CosmosCmpContext** | EF Core `DbContext` configured with the Cosmos DB provider. Maps the `Request` entity to the `Requests` container. |
| **CacheService** | Service class that wraps the `Calculations` Cosmos container. Stores/retrieves `OutputCache` documents. |
| **CommentService** | Service class that wraps the `Requests` Cosmos container for reading/writing `UserComments` documents. |
| **QuestionService** | Service class that wraps the `QuestionResponse` Cosmos container in the Site Assessment API. |
| **CloudTableManager** | Abstraction over Azure Table Storage operations. Used by all Table Storage service classes. |
| **AutoMapper** | .NET library for mapping between DTOs and domain models. Used across all three APIs. |
| **Application Insights** | Azure monitoring service for telemetry, logging, and performance tracking. Enabled in all APIs. |
| **SendGrid** | Third-party email service used for sending archive notifications and other system emails. |
| **SDTDBMigration** | .NET tool for migrating SDT data into the `SDTRequests` Cosmos container. |
| **SDTDataConnectivity / CMPDataMigration** | .NET tool for migrating CMP request data between environments/databases. |
| **AutoArchiveStoreRequest WebJob** | Scheduled Azure WebJob that auto-archives inactive requests in Cosmos DB and Azure SQL. |
| **ArchiveEmailNotification WebJob/Function** | Sends warning emails to users whose requests are approaching the archive deadline. |
| **Calculation Function** | Azure Function that performs dimensioning calculations and stores results in the `Calculations` Cosmos container. |

---

## User Roles

| Role | Description |
|---|---|
| **DIM Specialist** | Dimensioning specialist — core CMPDT user responsible for running dimensioning. |
| **Food Specialist** | Specialist for food solution dimensioning. |
| **Retailer** | The IKEA retailer/market initiating a store request. |
| **Admin** | Full system administrator with access to all configuration pages. |
| **Retail Space Planner** | Plans the retail space layout within a CMP. |
| **Process and Service Leader** | Oversees the process and service steps in the dimensioning workflow. |
| **Architect** | Responsible for architectural inputs to the dimensioning process. |
| **Retailer Architect** | An architect working on behalf of the retailer. |
| **CE & CF Planner** | Customer Experience and Customer Fulfilment planner. |
| **Stakeholder** | Read-only or limited access user with interest in request outcomes. |
| **Function Test User** | Used for testing purposes only. |
| **SAT Retailer** | Retailer user with access to the Site Assessment Tool. |
| **SAT Admin** | Administrator for the Site Assessment Tool. |
| **SAT User** | General user of the Site Assessment Tool. |
| **Capacity Assessment User** | User with access only to the Capacity Assessment module. |
