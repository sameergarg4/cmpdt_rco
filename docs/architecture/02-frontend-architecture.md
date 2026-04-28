# CMPDT — Frontend Architecture

## Technology Stack

| Item | Detail |
|---|---|
| Framework | Angular 9 |
| Language | TypeScript |
| Auth | `@azure/msal-angular` (Azure AD / OAuth2) |
| Styling | SCSS |
| Server-side rendering | Angular Universal (`tsconfig.server.json`) |
| HTTP | Angular `HttpClient` with custom interceptors |
| Routing | Lazy-loaded feature modules |

---

## Module Structure Diagram

```mermaid
graph TB
    subgraph Angular["Angular SPA — src/app"]
        AppModule["AppModule\n(app.module.ts)"]
        AppRouter["AppRoutingModule\n(app-routing.module.ts)"]
        MSALGuard["MsalGuard\n(Azure AD)"]

        subgraph LazyModules["Lazy-loaded Modules (code-split)"]
            LayoutMod["LayoutModule\n(main authenticated shell)"]
            SignupMod["SignupModule"]
            RoleMod["RoleSelectionModule\n(access denied / role pick)"]
            ErrorMod["ServerErrorModule"]
            NotFoundMod["NotFoundModule"]
        end

        subgraph LayoutPages["Feature Pages inside LayoutModule"]
            direction LR
            Home["Home / Dashboard"]
            Requests["New Store Requests"]
            SDTRequests["SDT Requests"]
            CMPComp["CMP Components"]
            CMPSim["CMP Simulation / Parking Sim"]
            Questionnaire["Questionnaire / SAT"]
            CapAssess["Capacity Assessment"]
            Archive["Archive Requests"]
            Reports["Reports\n(CMPDT Report, Compare, Excel Insights)"]
            AdminPages["Admin Pages\n(Templates, Master Data,\nParameters, Actions, Steps,\nDynamic Fields, Mapping)"]
            UserPages["User & Org Pages\n(Users, Org Mapping, Group Access)"]
            FoodSol["Food Solution Range"]
            CustomerMtg["Customer Meeting Points"]
            Downtime["Downtime Releases"]
        end

        subgraph Shared["Shared Layer (src/app/shared)"]
            direction TB
            Services["Services"]
            Interceptors["HTTP Interceptors"]
            Models["Models / Interfaces"]
            Pipes["Pipes"]
            Directives["Directives"]
            Guards["Guards\n(CanDeactivate)"]
            AuthModule["Auth Module\n(MSAL config)"]
        end
    end

    AppModule --> AppRouter
    AppRouter -->|canActivate: MsalGuard| LazyModules
    LayoutMod --> LayoutPages
    LayoutPages --> Shared
```

---

## Services Inventory

| Service | Responsibility | Talks To |
|---|---|---|
| `api.service.ts` | Base HTTP wrapper for all API calls | All backend APIs |
| `requests.service.ts` | CRUD for store requests | RequestManagement API |
| `cmp.service.ts` | CMP type/component operations | RequestManagement API |
| `user.service.ts` | User profile & permissions | UserManagement API |
| `graph.service.ts` | Microsoft Graph queries | Azure AD / Graph API |
| `jwt.service.ts` | Token decode & storage | Local (MSAL tokens) |
| `siteassessmentdetails.service.ts` | Site assessment CRUD | SiteAssessment API |
| `questions.service.ts` | Questionnaire operations | SiteAssessment API |
| `satlistofprojects.service.ts` | SAT project listing | SiteAssessment API |
| `parameter.service.ts` | Parameters management | RequestManagement API |
| `mapping.service.ts` | Area/country mapping | RequestManagement API |
| `archive.service.ts` | Archive operations | RequestManagement API |
| `cmpsimulation.service.ts` | Simulation calculations | RequestManagement API |
| `status.service.ts` | Request status management | RequestManagement API |
| `home.service.ts` / `home-page.service.ts` | Dashboard data | RequestManagement API |
| `alerts.service.ts` | In-app toast/alerts | Local (UI only) |
| `SidebarService.ts` | Sidebar state management | Local (UI only) |
| `logging.service.ts` | Client-side error logging | Application Insights |

---

## HTTP Interceptor Flow

```mermaid
sequenceDiagram
    participant Component
    participant HttpClient
    participant AuthInterceptor
    participant ErrorInterceptor
    participant API

    Component->>HttpClient: http.get('/api/...')
    HttpClient->>AuthInterceptor: intercept(request)
    AuthInterceptor->>AuthInterceptor: Attach Bearer token (MSAL)
    AuthInterceptor->>ErrorInterceptor: forward
    ErrorInterceptor->>API: HTTP Request
    API-->>ErrorInterceptor: Response / Error
    ErrorInterceptor-->>Component: Pass through or handle 401/500
```

---

## Routing Structure

```
/ (root)                    → LayoutModule  [MsalGuard]
  /home                     → Home / Dashboard
  /requests                 → New Store Requests
  /sdtrequests              → SDT Requests
  /cmp-comp                 → CMP Components
  /cmp-simulation           → CMP Simulation
  /questionnaire            → Questionnaire
  /capacity-assessment      → Capacity Assessment
  /archive-request          → Archive Requests
  /cmpdt-report             → CMPDT Reports
  /users                    → User Management
  /admin/*                  → Admin pages
  ...

/signup                     → SignupModule  (no guard)
/dummy                      → RoleSelectionModule [MsalGuard]
/error                      → ServerErrorModule
/not-found                  → NotFoundModule
**                          → redirect → /not-found
```
