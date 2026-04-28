# StRtS — Current-State Architecture (for Rewrite)

> **StRtS** = *Sales-to-Range-to-Space*. It is CMPDT's **space-sizing simulation tool**: a user enters sales ranges and article volumes for an IKEA store or meeting place, and StRtS calculates how many square metres of Showroom, Markethall, Self-Serve, and Warehouse are needed. Results can be saved and exported to Excel.
>
> Menu label in the UI is **"Capacity Assessment"** — that is the StRtS tool.

This folder is a **focused, rewrite-oriented** view of StRtS: every file, every call, every data store, every shared dependency.

---

## Diagram

![StRtS current architecture](diagrams/strts-current-architecture.png)

Source: [diagrams/strts-current-architecture.mmd](diagrams/strts-current-architecture.mmd)

---

## Documents in this folder

| # | File | What you will find |
|---|---|---|
| 1 | [01-file-inventory.md](01-file-inventory.md) | Every file touched by StRtS (frontend, backend, shared), its role, and whether replacing it affects other components. Includes rewrite hotspots. |
| 2 | [02-api-contracts.md](02-api-contracts.md) | Every HTTP endpoint StRtS uses — method, URL, request/response shapes, backend behaviour, auth. |
| 3 | [03-data-contracts.md](03-data-contracts.md) | Every field read from / written to each data store. Includes the Excel cell map and data-integrity gaps. |
| 4 | [04-calculation-flow.md](04-calculation-flow.md) | End-to-end trace of what happens when the user clicks **Calculate** — all Azure Table Storage tables read, formula evaluation order, parameter token conventions, response shape, and calculation-specific rewrite hotspots. |

---

## TL;DR — How StRtS Works Today

```
[Angular SPA]                    [Request Management API]                    [Azure]
capacity-assessment ──calculate──▶ CalculationController (STRTS branch) ──▶ Table:CalculatedFieldData (IsStRtS=true)
     component                                                           ──▶ Table:CalculationFormulas
                      ──save─────▶ StRtsSimulationController            ──▶ Table:StRtsSimulation
                      ──excel────▶ StRtsSimulationController            ──▶ Blob:user-files/StRtS_Simulation.xlsx
                                   (ClosedXML cell-by-cell)                   (template in, populated file out to browser)
```

- **One frontend file** owns the whole UI: `capacity-assessment.component.ts` (2,502 lines).
- **One backend controller** owns persistence + Excel: `StRtsSimulationController.cs` (574 lines).
- **The calculation engine is shared** with CMP Simulation, Parking Simulation, and Store Requests — you **cannot** replace it in isolation without coordinated changes.
- **Input + output data live as JSON strings** inside a single Azure Table Storage row. The database cannot query individual form fields.
- **The Excel template is a binary asset** in Azure Blob Storage; the code writes into ~hundreds of hard-coded cells.

---

## Top 10 Things to Know Before Rewriting

1. The UI is called "Capacity Assessment" in the menu — don't grep for "StRtS" in the frontend folder tree, you won't find a StRtS folder on the SPA side.
2. `simulationinsight/` is **not** StRtS — it's a separate insights dashboard.
3. The calculation endpoint (`POST /api/calculation/result`) is shared infrastructure; the STRTS case is a branch inside it driven by `CalculatedFieldData.IsStRtS == true`.
4. `InputData` and `OutputData` are **serialised JSON strings** in Table Storage — schema is defined only in the frontend.
5. `PartitionKey` is the constant `"STRTS"`. All rows sit in one partition. Fine today, but a scale ceiling.
6. `generateexceldata` has a hidden side effect: if `IsSaved=true`, it calls save internally.
7. Excel cell addresses are hard-coded — any shift of the template breaks the writer.
8. The legacy `Microsoft.WindowsAzure.Storage` SDK is used for both Blob and Table (the newer `Azure.Storage.Blobs` / `Azure.Data.Tables` are not in use). Plan to migrate.
9. Errors return raw exception messages to the client — do not preserve this in the rewrite.
10. No automated tests exist for `StRtsSimulationController` or the STRTS branch of `CalculationController`. Characterisation tests should be the first thing added before changing behaviour.

---

## Key Paths (quick copy)

**Frontend:**
- `MainUIApp/MainUIApp/ClientApp/src/app/layout/capacity-assessment/`

**Backend:**
- `RequestManagement/API/RequestApi/Controllers/StRtsSimulationController.cs`
- `RequestManagement/API/RequestApi/Controllers/CalculationController.cs` (lines ~1186-1300)
- `RequestManagement/API/RequestApi/Services/StRtsSimulationService.cs`
- `RequestManagement/API/RequestApi/Core/Data/StRtsSimulationEntity.cs`
- `RequestManagement/API/RequestApi/Core/Model/StRtsSimulation.cs`

**Config:**
- `RequestManagement/API/RequestApi/appsettings.json` — `StorageConnection`, `MyConfig:Container`

**Azure resources:**
- Storage account: `weucmpazstorage`
- Table: `StRtsSimulation` (PK=`STRTS`)
- Blob container: `user-files`
- Blob: `StRtS_Simulation.xlsx`
