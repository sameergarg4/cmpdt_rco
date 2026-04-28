# CMPDT — Recommendations

This folder contains clear, actionable recommendations uncovered while documenting the CMPDT architecture (with a deep-dive into StRtS / Capacity Assessment and the shared calculation engine).

Each recommendation lists:
- **What's wrong** (concrete, with file and line references)
- **Why it matters**
- **What to do** (concrete fix)
- **Priority** (P0 critical / P1 high / P2 medium / P3 low)

---

## Index

| # | Area | Title | Priority |
|---|---|---|---|
| 01 | Security | [Secrets in plaintext in appsettings.json](01-secrets-in-appsettings.md) | **P0** |
| 02 | Security | [SQL / NoSQL injection in Cosmos queries](02-cosmos-injection.md) | **P0** |
| 03 | Security | [Raw exception messages returned to clients](03-raw-exception-messages.md) | **P1** |
| 04 | Correctness | [Static mutable state on controllers (thread-safety)](04-static-controller-state.md) | **P0** |
| 05 | Correctness | [STRTS branch missing extractParams — silent token failure](05-strts-missing-extractparams.md) | **P1** |
| 06 | Correctness | [Interim formula evaluation order is table-scan, not SeqNumber](06-interim-formula-order.md) | **P1** |
| 07 | Correctness | [Silent "N/A" on any NCalc exception](07-silent-ncalc-errors.md) | **P1** |
| 08 | Architecture | [Formula rules stored as strings in Table Storage (no versioning, no tests)](08-formulas-as-data.md) | **P1** |
| 09 | Architecture | [Hard-coded Cosmos container names in Startup / Program](09-hardcoded-container-names.md) | **P2** |
| 10 | Architecture | [Duplicate DI registrations in Program.cs and Startup.cs](10-duplicate-di-registration.md) | **P2** |
| 11 | Architecture | [Legacy Microsoft.WindowsAzure.Storage SDK](11-legacy-storage-sdk.md) | **P2** |
| 12 | Architecture | [Input/Output stored as JSON strings in Table Storage](12-json-blobs-in-tables.md) | **P2** |
| 13 | Architecture | [Single hard-coded partition key "STRTS"](13-single-partition-key.md) | **P3** |
| 14 | Maintainability | [2,502-line Angular component for Capacity Assessment](14-giant-angular-component.md) | **P2** |
| 15 | Maintainability | [574-line controller mixing persistence + calculation + Excel](15-mixed-concern-controller.md) | **P2** |
| 16 | Maintainability | [Hard-coded Excel cell addresses](16-hardcoded-excel-cells.md) | **P2** |
| 17 | Maintainability | [Implicit save as side effect of generate-Excel endpoint](17-implicit-save-side-effect.md) | **P1** |
| 18 | Testability | [No automated tests on StRtS or the calculation engine](18-no-tests.md) | **P1** |
| 19 | Performance | [Every calculate re-reads 6 Table Storage tables](19-no-calc-caching.md) | **P2** |
| 20 | Performance | [Unbounded Cosmos query string concatenation with `SELECT *`](20-cosmos-select-star.md) | **P3** |

---

## How to use this folder

- **Start with P0 items** — they are the ones that can cause immediate harm (credentials leak, data corruption, production outage).
- Each recommendation is written so it can be handed to an engineer as a ticket.
- Code references use workspace-relative paths so they link directly in VS Code.

See also:
- [../strts-rewrite/](../strts-rewrite/) — detailed architecture docs for the StRtS rewrite
- [../functional-components/](../functional-components/) — high-level functional-component docs
