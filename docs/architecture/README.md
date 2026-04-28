# CMPDT Architecture Documentation

This directory contains the full system architecture documentation for the CMPDT project, including flow diagrams, component breakdowns, and connection details.

---

## Files

| File | Contents |
|---|---|
| [01-system-overview.md](01-system-overview.md) | High-level system architecture diagram, all components, key design decisions |
| [02-frontend-architecture.md](02-frontend-architecture.md) | Angular SPA structure, modules, services inventory, routing, HTTP interceptors |
| [03-backend-architecture.md](03-backend-architecture.md) | All three APIs (Request, SiteAssessment, UserManagement), Azure Functions, WebJobs |
| [04-data-architecture.md](04-data-architecture.md) | Database connections, Cosmos DB collections, Table Storage, data flow diagrams |
| [05-auth-and-security.md](05-auth-and-security.md) | Authentication flow (MSAL / Azure AD), token handling, user roles, API security |

---

## Quick Summary

```
CMPDT
├── Frontend     → Angular 9 SPA (MSAL auth, lazy modules, 40+ feature pages)
├── Shell Host   → ASP.NET Core (serves Angular in production)
├── APIs
│   ├── RequestManagement   → Core business API (SQL + CosmosDB + Table Storage)
│   ├── SiteAssessmentAPI   → SAT questionnaire API (CosmosDB + Blob)
│   └── UserManagement      → User directory API (Azure AD / MS Graph)
├── Background
│   ├── Azure Functions     → Calculation, Archive email
│   └── WebJobs             → Auto-archive, Archive email
└── Data
    ├── Azure SQL            → Relational data
    ├── Azure Cosmos DB      → Document data (requests, questionnaires)
    ├── Azure Table Storage  → Master/config data
    └── Azure Blob Storage   → File uploads
```
