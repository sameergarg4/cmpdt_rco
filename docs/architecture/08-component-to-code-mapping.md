# CMPDT — Component to Code Directory Mapping

This document maps each functional component/module of the CMPDT system to its exact directories and key source files.

---

## 1. Frontend SPA (Angular)

**Root:** `MainUIApp/MainUIApp/ClientApp/src/app/`

### 1.1 Application Shell & Routing
| What | Directory / File |
|---|---|
| App bootstrap | `MainUIApp/MainUIApp/ClientApp/src/app/app.module.ts` |
| Server-side rendering module | `MainUIApp/MainUIApp/ClientApp/src/app/app.server.module.ts` |
| Root routing | `MainUIApp/MainUIApp/ClientApp/src/app/app-routing.module.ts` |
| Root component | `MainUIApp/MainUIApp/ClientApp/src/app/app.component.ts` |
| Route animations | `MainUIApp/MainUIApp/ClientApp/src/app/router.animations.ts` |
| CanDeactivate guard | `MainUIApp/MainUIApp/ClientApp/src/app/can.component.deactivate.guard.ts` |

### 1.2 Authentication (MSAL / Azure AD)
| What | Directory / File |
|---|---|
| Auth state store | `MainUIApp/MainUIApp/ClientApp/src/app/shared/auth/` |
| JWT decode service | `MainUIApp/MainUIApp/ClientApp/src/app/shared/services/jwt.service.ts` |
| Microsoft Graph service | `MainUIApp/MainUIApp/ClientApp/src/app/shared/services/graph.service.ts` |
| HTTP error interceptor | `MainUIApp/MainUIApp/ClientApp/src/app/shared/services/http-error.interceptor.ts` |
| Role enum | `MainUIApp/MainUIApp/ClientApp/src/app/shared/enum/role.enum.ts` |
| Role selection (login flow) | `MainUIApp/MainUIApp/ClientApp/src/app/role-selection/` |
| Signup page | `MainUIApp/MainUIApp/ClientApp/src/app/signup/` |

### 1.3 Layout Shell (Authenticated Area)
| What | Directory / File |
|---|---|
| Layout module | `MainUIApp/MainUIApp/ClientApp/src/app/layout/layout.module.ts` |
| Layout routing | `MainUIApp/MainUIApp/ClientApp/src/app/layout/layout-routing.module.ts` |
| Layout component | `MainUIApp/MainUIApp/ClientApp/src/app/layout/layout.component.ts` |

### 1.4 Home / Dashboard
| What | Directory / File |
|---|---|
| Home page | `MainUIApp/MainUIApp/ClientApp/src/app/layout/home/` |
| Home service | `MainUIApp/MainUIApp/ClientApp/src/app/shared/services/home.service.ts` |
| Page title service | `MainUIApp/MainUIApp/ClientApp/src/app/shared/services/home-page.service.ts` |

### 1.5 Store Requests (New Store Requests)
| What | Directory / File |
|---|---|
| Requests feature module | `MainUIApp/MainUIApp/ClientApp/src/app/layout/requests/` |
| Requests service | `MainUIApp/MainUIApp/ClientApp/src/app/shared/services/requests.service.ts` |
| Status service | `MainUIApp/MainUIApp/ClientApp/src/app/shared/services/status.service.ts` |
| Actions service | `MainUIApp/MainUIApp/ClientApp/src/app/shared/services/actions.service.ts` |

### 1.6 SDT Requests
| What | Directory / File |
|---|---|
| SDT Requests module | `MainUIApp/MainUIApp/ClientApp/src/app/layout/sdtrequests/` |

### 1.7 CMP Components
| What | Directory / File |
|---|---|
| CMP components module | `MainUIApp/MainUIApp/ClientApp/src/app/layout/cmp-comp/` |
| Component service | `MainUIApp/MainUIApp/ClientApp/src/app/shared/services/component.service.ts` |

### 1.8 CMP Simulation
| What | Directory / File |
|---|---|
| Simulation feature module | `MainUIApp/MainUIApp/ClientApp/src/app/layout/cmp-simulation/` |
| Simulation component | `MainUIApp/MainUIApp/ClientApp/src/app/layout/cmp-simulation/cmp-simulation.component.ts` |
| Simulation service | `MainUIApp/MainUIApp/ClientApp/src/app/shared/services/cmpsimulation.service.ts` |
| Simulation insights | `MainUIApp/MainUIApp/ClientApp/src/app/layout/simulationinsight/` |

### 1.9 Parking Simulation
| What | Directory / File |
|---|---|
| Parking simulation module | `MainUIApp/MainUIApp/ClientApp/src/app/layout/parking-simulation/` |
| Parking simulation component | `MainUIApp/MainUIApp/ClientApp/src/app/layout/parking-simulation/parking-simulation.component.ts` |

### 1.10 Capacity Assessment
| What | Directory / File |
|---|---|
| Capacity assessment module | `MainUIApp/MainUIApp/ClientApp/src/app/layout/capacity-assessment/` |

### 1.11 Site Assessment Tool (SAT) — Frontend
| What | Directory / File |
|---|---|
| SAT questionnaire module | `MainUIApp/MainUIApp/ClientApp/src/app/layout/questionnaire/` |
| Questionnaire page | `MainUIApp/MainUIApp/ClientApp/src/app/layout/questionnaire-page/` |
| New assessment module | `MainUIApp/MainUIApp/ClientApp/src/app/layout/new-assessment/` |
| Site details form | `MainUIApp/MainUIApp/ClientApp/src/app/layout/sitedetailsform/` |
| SAT CMP format | `MainUIApp/MainUIApp/ClientApp/src/app/layout/sat-cmp-format/` |
| List of CMP types (SAT) | `MainUIApp/MainUIApp/ClientApp/src/app/layout/list-cmp-types-sat/` |
| List of projects (SAT) | `MainUIApp/MainUIApp/ClientApp/src/app/layout/list-projects/` |
| Questions service | `MainUIApp/MainUIApp/ClientApp/src/app/shared/services/questions.service.ts` |
| Site assessment service | `MainUIApp/MainUIApp/ClientApp/src/app/shared/services/siteassessmentdetails.service.ts` |
| SAT list of CMP types service | `MainUIApp/MainUIApp/ClientApp/src/app/shared/services/satlistofcmptypes.service.ts` |
| SAT list of projects service | `MainUIApp/MainUIApp/ClientApp/src/app/shared/services/satlistofprojects.service.ts` |
| Response options service | `MainUIApp/MainUIApp/ClientApp/src/app/shared/services/response-options.service.ts` |

### 1.12 Archive Requests
| What | Directory / File |
|---|---|
| Archive module | `MainUIApp/MainUIApp/ClientApp/src/app/layout/archive-request/` |
| Archive service | `MainUIApp/MainUIApp/ClientApp/src/app/shared/services/archive.service.ts` |

### 1.13 Reports & Insights
| What | Directory / File |
|---|---|
| CMPDT report module | `MainUIApp/MainUIApp/ClientApp/src/app/layout/cmpdt-report/` |
| Compare report | `MainUIApp/MainUIApp/ClientApp/src/app/layout/compare-report/` |
| Excel insights | `MainUIApp/MainUIApp/ClientApp/src/app/layout/excelinsights/` |
| Request calculations insights | `MainUIApp/MainUIApp/ClientApp/src/app/layout/request-calculations-insights/` |
| Request status insights | `MainUIApp/MainUIApp/ClientApp/src/app/layout/request-status-insights/` |
| User insights | `MainUIApp/MainUIApp/ClientApp/src/app/layout/user-insights/` |

### 1.14 Admin Pages
| What | Directory / File |
|---|---|
| CMP templates admin | `MainUIApp/MainUIApp/ClientApp/src/app/layout/poc-form/` |
| Dynamic form | `MainUIApp/MainUIApp/ClientApp/src/app/layout/dynamicform/` |
| Static form | `MainUIApp/MainUIApp/ClientApp/src/app/layout/staticform/` |
| Header field form | `MainUIApp/MainUIApp/ClientApp/src/app/layout/headerfieldform/` |
| Interim form | `MainUIApp/MainUIApp/ClientApp/src/app/layout/interimform/` |
| Formula form | `MainUIApp/MainUIApp/ClientApp/src/app/layout/formulaform/` |
| Action form | `MainUIApp/MainUIApp/ClientApp/src/app/layout/actionform/` |
| Steps form | `MainUIApp/MainUIApp/ClientApp/src/app/layout/stepsform/` |
| Mapping form | `MainUIApp/MainUIApp/ClientApp/src/app/layout/mappingform/` |
| Manage list form | `MainUIApp/MainUIApp/ClientApp/src/app/layout/managelistform/` |
| Parameters | `MainUIApp/MainUIApp/ClientApp/src/app/layout/parameters/` |
| Project types | `MainUIApp/MainUIApp/ClientApp/src/app/layout/projecttypes/` |
| Document category | `MainUIApp/MainUIApp/ClientApp/src/app/layout/documentcategory/` |
| Releases form | `MainUIApp/MainUIApp/ClientApp/src/app/layout/releasesform/` |
| Blank page | `MainUIApp/MainUIApp/ClientApp/src/app/layout/blank-page/` |
| Blade demo | `MainUIApp/MainUIApp/ClientApp/src/app/layout/bladedemo/` |
| Storage volume fields | `MainUIApp/MainUIApp/ClientApp/src/app/layout/storage-volume-fields/` |
| Split share | `MainUIApp/MainUIApp/ClientApp/src/app/layout/split-share/` |
| Help text | `MainUIApp/MainUIApp/ClientApp/src/app/layout/helptext/` |

### 1.15 User & Organisation Management — Frontend
| What | Directory / File |
|---|---|
| Users module | `MainUIApp/MainUIApp/ClientApp/src/app/layout/users/` |
| Organisation mapping | `MainUIApp/MainUIApp/ClientApp/src/app/layout/organizationmapping/` |
| Group accesses | `MainUIApp/MainUIApp/ClientApp/src/app/layout/components/` |
| User service | `MainUIApp/MainUIApp/ClientApp/src/app/shared/services/user.service.ts` |

### 1.16 Food Solution Range
| What | Directory / File |
|---|---|
| Food solution module | `MainUIApp/MainUIApp/ClientApp/src/app/layout/foodsoluction-range/` |

### 1.17 Customer Meeting Points
| What | Directory / File |
|---|---|
| CMP module | `MainUIApp/MainUIApp/ClientApp/src/app/layout/customermeetingpoints/` |

### 1.18 Rooms
| What | Directory / File |
|---|---|
| Room module | `MainUIApp/MainUIApp/ClientApp/src/app/layout/room/` |
| Rooms service | `MainUIApp/MainUIApp/ClientApp/src/app/shared/services/rooms.service.ts` |

### 1.19 Shared Services & Utilities
| What | Directory / File |
|---|---|
| All shared services | `MainUIApp/MainUIApp/ClientApp/src/app/shared/services/` |
| Shared models | `MainUIApp/MainUIApp/ClientApp/src/app/shared/models/` |
| Shared pipes | `MainUIApp/MainUIApp/ClientApp/src/app/shared/pipes/` |
| Shared directives | `MainUIApp/MainUIApp/ClientApp/src/app/shared/directives/` |
| Shared modules index | `MainUIApp/MainUIApp/ClientApp/src/app/shared/modules/` |
| Mock data | `MainUIApp/MainUIApp/ClientApp/src/app/shared/mock/` |
| Alert component | `MainUIApp/MainUIApp/ClientApp/src/app/_alert/` |
| Repeat utility | `MainUIApp/MainUIApp/ClientApp/src/app/repeat/` |
| Error pages | `MainUIApp/MainUIApp/ClientApp/src/app/server-error/`, `src/app/not-found/` |

---

## 2. SPA Host (ASP.NET Core Shell)

**Root:** `MainUIApp/MainUIApp/`

| What | File |
|---|---|
| Entry point | `MainUIApp/MainUIApp/Program.cs` |
| Startup / middleware | `MainUIApp/MainUIApp/Startup.cs` |
| CMP proxy controller | `MainUIApp/MainUIApp/Controllers/CMPController.cs` |
| App configuration | `MainUIApp/MainUIApp/appsettings.json` |
| Docker config | `MainUIApp/Dockerfile` |
| Solution file | `MainUIApp/MainUIApp.sln` |
| CI/CD pipeline (UI) | `azure-pipeline-UI.yml` |

---

## 3. Request Management API

**Root:** `RequestManagement/API/RequestApi/`

### 3.1 Entry & Configuration
| What | File |
|---|---|
| Entry point / DI wiring | `RequestManagement/API/RequestApi/Program.cs` |
| Legacy startup | `RequestManagement/API/RequestApi/Startup.cs` |
| DTO mapping config | `RequestManagement/API/RequestApi/AutoMapping.cs` |
| App configuration | `RequestManagement/API/RequestApi/appsettings.json` |
| Docker config | `RequestManagement/API/Dockerfile` |

### 3.2 Controllers
| Component | Controller File |
|---|---|
| New Store Requests | `Controllers/NewStoreRequestsController.cs` |
| SDT Requests | `Controllers/SDTRequestsController.cs` |
| CMP Templates | `Controllers/CMPTemplateController.cs` |
| Calculations | `Controllers/CalculationController.cs` |
| Calculated Fields | `Controllers/CalculatedFieldController.cs` |
| Master Data | `Controllers/MasterDataController.cs` |
| Admin operations | `Controllers/AdminController.cs` |
| File uploads | `Controllers/FileUploadController.cs` |
| SAT file uploads | `Controllers/SatFileUploadController.cs` |
| Email (SendGrid) | `Controllers/SendgridMailAppController.cs` |
| Email content | `Controllers/EmailContentController.cs` |
| CMPDT insights | `Controllers/CMPDTInsightsController.cs` |
| Dimension report | `Controllers/CMPDimensionReportController.cs` |
| StRtS simulation | `Controllers/StRtsSimulationController.cs` |
| Step actions (workflow) | `Controllers/StepActionAdminController.cs` |
| Store request status | `Controllers/StoreRequestStatusController.cs` |
| Downtime releases | `Controllers/DowntimeReleaseController.cs` |
| Food solution range | `Controllers/FoodSolutionController.cs` |
| Customer meeting points | `Controllers/CustomerMeetingPointsController.cs` |
| Requestor country mapping | `Controllers/RequestorCountryMappingController.cs` |
| Group accesses | `Controllers/GroupAccessesController.cs` |
| Parameter areas | `Controllers/ParameterAreaController.cs` |
| Project types | `Controllers/ProjectTypesController.cs` |
| Exception logging | `Controllers/ExceptionLogController.cs` |
| Unit tests endpoint | `Controllers/UnittestController.cs` |

### 3.3 Services
| Service | File |
|---|---|
| Master data (Table Storage) | `Services/MasterDataService.cs` |
| CMP templates (Table Storage) | `Services/CMPTemplateService.cs` |
| Components (Table Storage) | `Services/ComponentsService.cs` |
| Calculation formulas (Table Storage) | `Services/CalculationFormulaService.cs` |
| Calculated fields (Table Storage) | `Services/CalculatedFieldService.cs` |
| Parameter areas (Table Storage) | `Services/ParameterAreaService.cs` |
| Split share data (Table Storage) | `Services/SpliShareDataService.cs` |
| Storage volume space (Table Storage) | `Services/StorageVolumeSpaceService.cs` |
| New storage volume space (Table Storage) | `Services/NewStorageVolumeSpaceService.cs` |
| Step action admin (Table Storage) | `Services/StepActionAdminService.cs` |
| Downtime release (Table Storage) | `Services/DowntimeReleaseService.cs` |
| Food solution (Table Storage) | `Services/FoodSolutionService.cs` |
| Exception log (Table Storage) | `Services/ExceptionLogService.cs` |
| RU consumption log (Table Storage) | `Services/RUConsumptionLogService.cs` |
| Email content (Table Storage) | `Services/EmailContentService.cs` |
| Component help text (Table Storage) | `Services/ComponentHelpTextService.cs` |
| StRtS simulation (Table Storage) | `Services/StRtsSimulationService.cs` |
| Calculations cache (Cosmos DB) | `Services/CacheService.cs` |
| User comments (Cosmos DB) | `Services/CommentService.cs` |
| CMP dimension report (SQL) | `Services/CMPDimensionReportService.cs` |
| Countries | `Services/CountriesService.cs` |

### 3.4 Infrastructure / Data Access
| What | File |
|---|---|
| Cosmos EF Core context (Requests, SDTRequests) | `Infrastructure/CosmosCmpContext.cs` |
| SQL EF Core context (DimensioningData) | `Infrastructure/DimensionSqlDbContext.cs` |
| Azure Table Storage manager | `Core/Data/CloudTableManager.cs` (via `ICloudTableManager`) |
| SQL EF models | `model/CmpContext.cs`, `model/*.cs` |

### 3.5 Domain Models
| What | Directory |
|---|---|
| Cosmos domain models (Request, OutputCache, etc.) | `Core/Model/` |
| Azure Table Storage entity models | `Core/Data/` |
| API request DTOs | `Core/Request/` |
| API response DTOs | `Core/Response/` |
| SQL EF models | `model/` |
| CMP templates | `CMPTemplates/` |

### 3.6 DB Migrations (SQL)
| What | Directory |
|---|---|
| EF Core migrations | `Migrations/` |
| Migration snapshot | `Migrations/CmpContextModelSnapshot.cs` |

### 3.7 Tests
| What | Directory |
|---|---|
| Unit tests | `RequestManagement/API/RequestApI.Tests/` |
| Calculation tests | `RequestManagement/API/RequestApI.Tests/CalculationTests.cs` |
| Store request tests | `RequestManagement/API/RequestApI.Tests/StoreRequestsTests.cs` |

---

## 4. Site Assessment API (SAT)

**Root:** `SiteAssessmentAPI/API/SiteAssessmentToolApi/SiteAssessmentToolApi/`

| What | File / Directory |
|---|---|
| Entry point | `Program.cs` |
| Startup / DI | `Startup.cs` |
| App config | `appsettings.json` |
| Docker config | `SiteAssessmentAPI/API/SiteAssessmentToolApi/Dockerfile` |
| **Controllers** | `Controllers/` |
| Assessments | `Controllers/AssessmentController.cs` |
| Questionnaire | `Controllers/QuestionarieController.cs` |
| Questionnaire admin | `Controllers/QuestionnaireAdminController.cs` |
| Site details | `Controllers/SiteDetailsController.cs` |
| Response options | `Controllers/ResponseOptionsController.cs` |
| File upload | `Controllers/FileUploadController.cs`, `Controllers/UploadController.cs` |
| Master data | `Controllers/MasterDataController.cs` |
| **Services** | `Service/` |
| Question service (Cosmos) | `Service/QuestionService.cs` |
| Assessment service (Cosmos) | `Service/AssessmentService.cs` |
| Site details service | `Service/SiteDetailsService.cs` |
| Response options service | `Service/ResponseOptionsService.cs` |
| Master data service | `Service/MasterDataService.cs` |
| Project service | `Service/ProjectService.cs` |
| **Cloud / Storage** | `CloudManager/` |
| Blob storage abstraction | `CloudManager/` |
| **Domain models** | `Core/Model/` |
| **Exceptions** | `Exceptions/` |
| **Infrastructure** | `InfraStructure/` |

---

## 5. User Management API

**Root:** `UserManagement/API/API/`

| What | File / Directory |
|---|---|
| Entry point | `Program.cs` |
| Startup / DI | `Startup.cs` |
| App config | `appsettings.json` |
| Docker config | `UserManagement/Dockerfile` |
| User directory (MS Graph) | `Controllers/MyDirectoryController.cs` |
| Exception logging | `Controllers/ExceptionLogController.cs` |
| Common utilities | `Common/` |
| Extensions | `Extensions/` |
| Interfaces | `Interfaces/` |
| Models | `Models/` |
| Services | `Services/` |
| Data | `Data/` |

---

## 6. Calculation Azure Function

**Root:** `Functions/Calculation/Calculation/`

| What | File / Directory |
|---|---|
| Function trigger | `Calculate.cs` |
| Services | `Services/` |
| Repositories | `Repositories/` |
| Models | `Models/` |
| Utilities | `Utilities/` |
| Component config | `components.json` |
| DB scripts | `database/` |
| Function config | `host.json` |
| Project file | `Calculation.csproj` |

---

## 7. Archive Email Notification Azure Function

**Root:** `Functions/ArchiveEmailNotification/`

| What | File / Directory |
|---|---|
| Function trigger | `AutoArchiveNotification.cs` |
| Entry point | `Program.cs` |
| Startup | `Startup.cs` |
| Helpers / Constants | `Helpers/` |
| Function config | `host.json` |

---

## 8. AutoArchive Store Request WebJob

**Root:** `WebJobs/AutoArchiveStoreRequest/`

| What | File / Directory |
|---|---|
| Main program (scheduler + logic) | `Program.cs` |
| Domain models | `Model/` |

---

## 9. Archive Email Notification WebJob

**Root:** `WebJobs/ArchiveEmailNotification/`

| What | File / Directory |
|---|---|
| Main program | `Program.cs` |
| Cosmos DB service | `Services/CosmosDbService.cs` |
| Domain models | `Model/` |

---

## 10. SDT DB Migration Tool

**Root:** `SDTDBMigration/`

| What | File / Directory |
|---|---|
| Migration app entry | `SDTDBMigration.App/Program.cs` |
| Data layer | `SDTDBMIgration.DataLayer/` |
| App settings | `SDTDBMigration.App/AppSettings.json` |
| Solution | `SDTDBMigration.sln` |

---

## 11. SDT Data Connectivity / CMP Data Migration

**Root:** `SDTDataConnectivity/`

| What | File / Directory |
|---|---|
| CMP data migration app | `CMPDataMigration/CMPDataMigration/` |
| CMP Cosmos DB service | `CMPDataMigration/CMPDataMigration/CosmosDbService.cs` |
| CMP request migration logic | `CMPDataMigration/CMPDataMigration/RequestDataMigration.cs` |
| SDT data migration app | `SDTDataMigration/` |
| SDT SQL stored procedure backup | `SDTDataMigration/SQLBackupFile/GetSDTStoreData_StoredProcedure.txt` |

---

## 12. CI/CD Pipelines

| What | File |
|---|---|
| Main pipeline (APIs + Functions) | `azure-pipelines.yml` |
| UI pipeline (Angular + Shell) | `azure-pipeline-UI.yml` |
| SonarQube build | `SonarBuild.yml` |

---

## 13. Summary Matrix

| Component | Frontend Dir | Backend Dir | Key Files |
|---|---|---|---|
| **Store Requests** | `layout/requests/` | `Controllers/NewStoreRequestsController.cs` | `model/NewStoreRequest.cs`, `Core/Model/Request.cs`, Cosmos `Requests` |
| **SDT Requests** | `layout/sdtrequests/` | `Controllers/SDTRequestsController.cs` | `Core/Model/SDTRequest/`, Cosmos `SDTRequests` |
| **CMP Simulation** | `layout/cmp-simulation/` | `Controllers/CalculationController.cs` | `Services/CacheService.cs`, Cosmos `Calculations` |
| **Parking Simulation** | `layout/parking-simulation/` | `Controllers/CalculationController.cs` | `Services/ParameterAreaService.cs`, `Services/StorageVolumeSpaceService.cs` |
| **StRtS Simulation** | `layout/simulationinsight/` | `Controllers/StRtsSimulationController.cs` | `Services/StRtsSimulationService.cs`, Table `StRtsSimulation` |
| **SAT** | `layout/questionnaire/`, `layout/new-assessment/` | `SiteAssessmentAPI/.../Controllers/` | `Service/QuestionService.cs`, Cosmos `QuestionResponse`, `Assessment` |
| **Capacity Assessment** | `layout/capacity-assessment/` | `Controllers/CalculationController.cs` | Role: `CAPACITYASSESSMENTUSER` |
| **CMP Dimensions / Report** | `layout/cmpdt-report/`, `layout/compare-report/` | `Controllers/CMPDimensionReportController.cs` | `Services/CMPDimensionReportService.cs`, SQL `DimensioningData` |
| **Archive** | `layout/archive-request/` | WebJobs + `CalculationController` | `Services/CacheService.cs`, Cosmos `Requests`, SQL |
| **User Management** | `layout/users/` | `UserManagement/API/API/Controllers/MyDirectoryController.cs` | Microsoft Graph API |
| **Admin / Master Data** | `layout/parameters/`, `layout/poc-form/`, etc. | `Controllers/AdminController.cs`, `MasterDataController.cs` | Table Storage tables |
| **Email Notifications** | — | `Controllers/SendgridMailAppController.cs` | `Services/EmailContentService.cs`, Table `AutoEmailContent` |
| **Calculation Function** | — | `Functions/Calculation/Calculation/` | `Calculate.cs`, Cosmos `Calculations`, SQL `DimensioningData` |
| **Auto Archive** | — | `WebJobs/AutoArchiveStoreRequest/Program.cs` | Cosmos `Requests`, SQL |
