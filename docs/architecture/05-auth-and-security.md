# CMPDT — Authentication & Security Flow

## Auth Technology

| Component | Technology |
|---|---|
| Identity Provider | Azure Active Directory (Azure AD) |
| Frontend Auth | `@azure/msal-angular` (MSAL v2) |
| Protocol | OAuth 2.0 / OpenID Connect |
| Token type | JWT Bearer tokens |
| Route protection | `MsalGuard` on all authenticated routes |

---

## Authentication Flow Diagram

```mermaid
sequenceDiagram
    participant User
    participant Angular as Angular SPA
    participant MsalGuard
    participant AzureAD as Azure Active Directory
    participant API as Backend API

    User->>Angular: Navigate to protected route
    Angular->>MsalGuard: canActivate()
    MsalGuard->>MsalGuard: Check for cached token

    alt No valid token
        MsalGuard->>AzureAD: Redirect to Azure AD login
        AzureAD-->>User: Login page
        User->>AzureAD: Enter credentials
        AzureAD-->>Angular: Return JWT access token + id token
        Angular->>Angular: Cache token (MSAL cache)
    end

    MsalGuard-->>Angular: Route access granted
    Angular->>Angular: HTTP Interceptor attaches Bearer token
    Angular->>API: HTTP request + Authorization: Bearer <token>
    API->>AzureAD: Validate token (JWKS endpoint)
    AzureAD-->>API: Token valid / claims
    API-->>Angular: Response data
```

---

## Token Flow in Angular

```mermaid
graph LR
    subgraph Angular
        MSALService["MSAL Service\n(token acquisition)"]
        HTTPInterceptor["HTTP Interceptor\n(http-error.interceptor.ts)"]
        JwtService["jwt.service.ts\n(token decode/read)"]
        GraphService["graph.service.ts\n(MS Graph calls)"]
        UserService["user.service.ts\n(user profile)"]
    end

    MSALService -->|acquireTokenSilent / popup| AzureAD["Azure AD"]
    MSALService --> HTTPInterceptor
    HTTPInterceptor -->|injects Bearer token| AllAPIs["All API Calls"]
    MSALService --> JwtService
    GraphService -->|uses Graph token| MicrosoftGraph["Microsoft Graph API"]
    UserService --> GraphService
```

---

## User Roles & Access

| Role | Access Level | Entry Point |
|---|---|---|
| Standard User | Can create/view own requests | `/requests`, `/home` |
| Assessor | Can fill site assessments | `/questionnaire`, `/new-assessment` |
| Admin | Full access including template/config | `/admin/*` |
| Group-based access | Managed via `GroupAccessesController` | Org mapping pages |

- New users land on `/signup` to register (no auth guard on this route).
- Unauthorised/unrecognised roles are redirected to `/dummy` (RoleSelectionModule / access-denied page).

---

## API Security

- All APIs expect **Bearer JWT tokens** in the `Authorization` header.
- CORS policies are configured per-API in `Startup.cs`.
- The `UserManagement API` calls **Microsoft Graph** using a service principal / app registration to query Azure AD for user directory data.
- Exception logs (including security exceptions) are stored in Azure SQL via `ExceptionLogController`.
