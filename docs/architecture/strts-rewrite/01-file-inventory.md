# StRtS — File Inventory & Developer Guide

**Purpose:** Everything a developer needs to understand before rewriting the StRtS (Sales-to-Range-to-Space) simulation tool.
**Scope:** Every file that is touched when StRtS runs, its role, and whether it is shared with another component.

---

## ⚠ Quick Orientation: Two Things Named "StRtS"

| Label | Actual URL | Actual frontend file | What it is |
|---|---|---|---|
| **Capacity Assessment** menu item | `/capacity-assessment` | `layout/capacity-assessment/capacity-assessment.component.ts` | **This is the real StRtS simulation UI** (form input → calculation → save → Excel). Called "Capacity Assessment" in the menu but is the StRtS tool internally. |
| **Simulation Insight** menu item | `/simulationinsight-form` | `layout/simulationinsight/simulationinsight.component.ts` | **Not StRtS.** This is the CMPDT *insights dashboard* (graphs by org/country) — don't confuse it with StRtS. |

Everywhere below, "StRtS" = the Capacity Assessment page and its backend.

---

## File Inventory

### 1 — Frontend (Angular SPA)

| File | Role | Shared with other components? |
|---|---|---|
| [MainUIApp/MainUIApp/ClientApp/src/app/layout/capacity-assessment/capacity-assessment.component.ts](../../../MainUIApp/MainUIApp/ClientApp/src/app/layout/capacity-assessment/capacity-assessment.component.ts) | **Main UI controller.** 2,502 lines. Holds the entire form state, performs local helper math (`calculateRangeShowroom`, `calculateRangeMarkethall`), builds the request payload for the calculation API, renders the result back into the form, triggers save, and triggers Excel generation. | ❌ StRtS-only |
| [MainUIApp/MainUIApp/ClientApp/src/app/layout/capacity-assessment/capacity-assessment.component.html](../../../MainUIApp/MainUIApp/ClientApp/src/app/layout/capacity-assessment/capacity-assessment.component.html) | Template — the full input form (rangeSR*, rangeMH*, spaceSR*, spaceMH*, etc.). Complex — reflects the Excel sheet layout 1:1. | ❌ StRtS-only |
| [MainUIApp/MainUIApp/ClientApp/src/app/layout/capacity-assessment/capacity-assessment.component.css](../../../MainUIApp/MainUIApp/ClientApp/src/app/layout/capacity-assessment/capacity-assessment.component.css) | Styling for the form. | ❌ StRtS-only |
| [MainUIApp/MainUIApp/ClientApp/src/app/layout/capacity-assessment/capacity-assessment.module.ts](../../../MainUIApp/MainUIApp/ClientApp/src/app/layout/capacity-assessment/capacity-assessment.module.ts) | Angular module declaration. | ❌ StRtS-only |
| [MainUIApp/MainUIApp/ClientApp/src/app/layout/capacity-assessment/capacity-assessment-routing.module.ts](../../../MainUIApp/MainUIApp/ClientApp/src/app/layout/capacity-assessment/capacity-assessment-routing.module.ts) | Routes `path: ''` → `CapacityAssessmentComponent`. | ❌ StRtS-only |
| [MainUIApp/MainUIApp/ClientApp/src/app/layout/layout-routing.module.ts](../../../MainUIApp/MainUIApp/ClientApp/src/app/layout/layout-routing.module.ts) | Line 56 — wires `/capacity-assessment` lazy-loaded route, guards with `[Role.CAPACITYASSESSMENTUSER, Role.DIMSPECIALIST]` and `[CapabilityTypes.CMPDT, CapabilityTypes.SalesToRangeToSpace]`. | ✅ shared — central router |
| [MainUIApp/MainUIApp/ClientApp/src/app/shared/auth/state/RoleSelectionService.ts](../../../MainUIApp/MainUIApp/ClientApp/src/app/shared/auth/state/RoleSelectionService.ts) | Holds `isStRtSRole` flag used to toggle the StRtS menu on/off. | ✅ shared — auth state |
| [MainUIApp/MainUIApp/ClientApp/src/app/layout/components/header/header.component.ts](../../../MainUIApp/MainUIApp/ClientApp/src/app/layout/components/header/header.component.ts) | Menu rendering — checks `isStRtSRole` to decide visibility (lines 45, 161, 205, 261). | ✅ shared — layout chrome |
| `MainUIApp/.../shared/ApiService` (`httpService`) | Generic HTTP wrapper used for every API call. | ✅ shared — all SPA components |
| `MainUIApp/.../environments/environment.ts` | Defines `requestmanagement_api_url` (base URL for the API). | ✅ shared — all SPA components |

**Key observations for rewrite:**
- The component is **form-heavy** — ~150+ form fields that mirror specific Excel cells. A rewrite should decouple the UI schema from the Excel layout.
- Local math in `calculateRangeShowroom()` / `calculateRangeMarkethall()` **only computes totals** for display; the real calculation happens server-side via `/api/calculation/result`.
- File size (2,502 lines, single component) is a strong refactor candidate — split into sub-components per section (SR ranges, MH ranges, SR spaces, MH spaces, SS/Warehouse, output grid).

---

### 2 — Backend (Request Management API)

| File | Role | Shared? |
|---|---|---|
| [RequestManagement/API/RequestApi/Controllers/StRtsSimulationController.cs](../../../RequestManagement/API/RequestApi/Controllers/StRtsSimulationController.cs) | **The StRtS-specific controller.** 574 lines. 4 endpoints (see API contract doc). Holds the Excel generation logic (hundreds of `page.Cell("X##").Value = ...` assignments). | ❌ StRtS-only |
| [RequestManagement/API/RequestApi/Services/IStRtsSimulation.cs](../../../RequestManagement/API/RequestApi/Services/IStRtsSimulation.cs) | Interface — 2 methods: `AddorUpdateItemAsync`, `GetList`. | ❌ StRtS-only |
| [RequestManagement/API/RequestApi/Services/StRtsSimulationService.cs](../../../RequestManagement/API/RequestApi/Services/StRtsSimulationService.cs) | Implementation — thin wrapper over `ICloudTableManager` targeting the `StRtsSimulation` table. | ❌ StRtS-only |
| [RequestManagement/API/RequestApi/Core/Data/StRtsSimulationEntity.cs](../../../RequestManagement/API/RequestApi/Core/Data/StRtsSimulationEntity.cs) | Azure Table Storage entity (`TableEntity`). Fields: `Country`, `City`, `BusinessUnitCode`, `CMPFormat`, `DataValidForFY`, `InputData` (JSON string), `OutputData` (JSON string). | ❌ StRtS-only |
| [RequestManagement/API/RequestApi/Core/Model/StRtsSimulation.cs](../../../RequestManagement/API/RequestApi/Core/Model/StRtsSimulation.cs) | DTO sent from the SPA. Adds `IsSaved` flag (tells `generateexceldata` whether to also save). | ❌ StRtS-only |
| [RequestManagement/API/RequestApi/Controllers/CalculationController.cs](../../../RequestManagement/API/RequestApi/Controllers/CalculationController.cs) | **Shared calculation engine.** Line 1186 handles `FormulaType == "STRTS"`: reads `CalculatedFieldData` rows where `IsStRtS == true` and evaluates their NCalc formulas to produce output labels (`SRSpaceNeed`, `MHSpaceNeed`, etc.). | ✅ shared — CMP Simulation, Parking Simulation, Store Requests all use this controller |
| [RequestManagement/API/RequestApi/Core/Data/CalculatedFieldDataEntity.cs](../../../RequestManagement/API/RequestApi/Core/Data/CalculatedFieldDataEntity.cs) | Line 28 — `public bool IsStRtS { get; set; }` — the single flag that distinguishes StRtS formula rows. | ✅ shared — all calculated fields |
| [RequestManagement/API/RequestApi/Core/Data/CloudTableManager.cs](../../../RequestManagement/API/RequestApi/Core/Data/CloudTableManager.cs) | Generic Azure Table Storage wrapper (`InsertEntityAsync`, `GetAll`). | ✅ shared — every Table Storage service |
| [RequestManagement/API/RequestApi/Program.cs](../../../RequestManagement/API/RequestApi/Program.cs) | Lines 203-206 — DI registration: `AddTransient<Func<string, IStRtsSimulation>>` factory pattern (binds to table name `"StRtsSimulation"`). | ✅ shared — DI root |
| [RequestManagement/API/RequestApi/Startup.cs](../../../RequestManagement/API/RequestApi/Startup.cs) | Lines 189-192 — legacy duplicate of the same registration. | ✅ shared |
| [RequestManagement/API/RequestApi/appsettings.json](../../../RequestManagement/API/RequestApi/appsettings.json) | Lines 31-32 — `storageAccountCSPROD` connection string + `"Container": "user-files"` (where the Excel template lives). | ✅ shared |

**Key observations for rewrite:**
- The controller **mixes three concerns**: persistence, calculation (via shared API), and Excel generation. Each of these should be its own class.
- Excel cell addresses (`C4`, `H4`, `C14`, …) are **hard-coded by ordinal position** — if the Excel template shifts by one row, dozens of cells break. A rewrite should use named ranges or a mapping config.
- `generateexceldata` optionally calls `Savestrtssimulation` internally (`if (simulationDataObj.IsSaved) await Savestrtssimulation(...)`) — a subtle side effect for a "generate Excel" endpoint.
- The calculation path is **coupled to NCalc expressions** stored in Azure Table Storage. A rewrite may want pure, testable C# functions or a declarative rule set.

---

### 3 — Data Stores

| Store | What StRtS uses | Read / Write | Shared? |
|---|---|---|---|
| **Azure Table Storage — `StRtsSimulation`** (account `weucmpazstorage`) | One row per Business Unit Code. Fields: `Country`, `City`, `BusinessUnitCode`, `CMPFormat`, `DataValidForFY`, `InputData` (big JSON blob), `OutputData` (big JSON blob). `PartitionKey` is constant `"STRTS"`. | Read + Write | ❌ StRtS-only |
| **Azure Table Storage — `CalculatedFieldData`** | Rows flagged `IsStRtS = true` are the formulas the calculation engine evaluates in the STRTS branch. | Read | ✅ shared (same table holds rules for other tools too) |
| **Azure Table Storage — `CalculationFormulas`** | Additional formula rules. | Read (for STRTS output fields) | ✅ shared |
| **Azure Table Storage — `ParameterAreaData`, `SplitShareData`, `StorageVolumeSpaceParams`** | Support data if referenced by StRtS formulas (many STRTS formulas reference `split`, `svsp`, `param` typed values). | Read | ✅ shared |
| **Azure Blob Storage — `user-files/StRtS_Simulation.xlsx`** (account `weucmpazstorage`) | The Excel template with two worksheets (`StRtS Input`, `StRtS Output`). Downloaded, populated via ClosedXML cell-by-cell, streamed back to the user. | Read (template) + Write (stream only, no modification of blob) | ⚠ shared container — lives next to user request uploads |
| **Azure SQL — `RequestorxCountry`** | Country/city dropdown values. | Read | ✅ shared |

---

### 4 — External Services

| Service | Used for | Shared? |
|---|---|---|
| Azure AD (via MSAL) | Login + JWT for role-gating | ✅ shared |
| ClosedXML library (.NET) | Cell-by-cell Excel population | ✅ shared |
| NCalc library (.NET) | Formula expression evaluation in `CalculationController` | ✅ shared |

---

## Runtime Sequence (Happy Path)

1. **Login** → user has `CAPACITYASSESSMENTUSER` or `DIMSPECIALIST` role; MSAL issues JWT.
2. **Navigate** → `/capacity-assessment` (guarded by `AuthGuard`).
3. **Form loads** → SPA calls:
   - `GET /api/requestorcountrymapping/countries/{userId}` → country list
   - `GET /api/requestorcountrymapping/cities/{country}` → city list on country change
   - `GET /api/strtssimulation/listofsavedBucodes` → dropdown of saved BU codes
4. **User fills the form** and clicks "Calculate".
5. **SPA → `POST /api/calculation/result`** with `formulaType: "STRTS"` and a `model` array of ~150 typed parameters.
   - Controller routes to the STRTS branch (CalculationController.cs:1186)
   - Loads `CalculatedFieldData` rows where `IsStRtS = true`, evaluates each via NCalc
   - Appends results and returns `[{labelName, value, unit, outputType}]`
6. **SPA renders results** into the output grid.
7. **User clicks "Save"** → **SPA → `POST /api/strtssimulation/savestrtssimulation`** with `StRtsSimulation` DTO.
   - Controller serialises `InputData`/`OutputData` as JSON strings, upserts to `StRtsSimulation` table (matches on `BusinessUnitCode`).
8. **User clicks "Generate Excel"** → **SPA → `POST /api/strtssimulation/generateexceldata`**.
   - If `IsSaved = true`, controller calls `Savestrtssimulation` first
   - Downloads `StRtS_Simulation.xlsx` from Blob Storage
   - Populates `StRtS Input` worksheet (cells C4 → C112)
   - Populates `StRtS Output` worksheet (cells B3 → J80+)
   - Streams the file back to the browser for download

---

## Rewrite Hotspots (What Hurts Today)

| Problem | Where | Impact on rewrite |
|---|---|---|
| Single 2,502-line Angular component | `capacity-assessment.component.ts` | Split into sub-components per section; introduce a form state model/store (NgRx, signals, or a plain service). |
| Single 574-line controller doing 3 jobs | `StRtsSimulationController.cs` | Separate into `StRtsPersistenceController`, `StRtsExcelController`, and a `StRtsExcelWriter` class. |
| Hard-coded Excel cell addresses | `generateexceldata` method | Use a field-to-cell mapping table in config, or use named ranges in the Excel template. |
| Implicit save on Excel generation | `generateexceldata` checks `IsSaved` | Separate endpoints — never save as a side-effect of reporting. |
| Calculation logic living in Table Storage rows (NCalc strings) | `CalculatedFieldData` | Consider moving to versioned, code-reviewed formulas (C# policies, or at least a git-tracked config file). |
| `InputData` / `OutputData` stored as JSON strings in a TableEntity | `StRtsSimulationEntity` | Move to a document store (Cosmos DB) or flatten into typed columns in SQL so the data can be queried. |
| No DTOs for the calculation request | generic `{model:[{type,name,value}]}` | Introduce a typed `StRtsCalculationRequest` record with explicit fields. |
| DI registration duplicated in `Program.cs` and `Startup.cs` | both files | Remove the legacy `Startup.cs` registration. |
| Frontend does local totals math the server later recomputes | `calculateRangeShowroom()`, `calculateRangeMarkethall()` | Push all math server-side or reuse the same formula engine on both sides. |
| Excel template shared in `user-files` container alongside user uploads | Blob container | Use a separate `templates` container for system assets. |

---

## What is StRtS-only vs. Shared (Summary)

### StRtS-only (safe to replace freely)
- Everything under `layout/capacity-assessment/`
- `StRtsSimulationController.cs` (endpoints + Excel generation logic)
- `StRtsSimulationService.cs` + `IStRtsSimulation.cs`
- `StRtsSimulationEntity.cs` + `StRtsSimulation.cs` (Core/Model)
- Azure Table `StRtsSimulation`
- Blob `StRtS_Simulation.xlsx`

### Shared (must be preserved or migrated carefully)
- `CalculationController` (used by CMP Simulation, Parking Simulation, Store Requests)
- `CalculatedFieldData` table (`IsStRtS` flag is the only StRtS-specific piece)
- `CloudTableManager` / generic Table Storage infrastructure
- Blob container `user-files` (not the file itself — the container is shared with user uploads)
- `layout-routing.module.ts`, `RoleSelectionService`, `header.component.ts` (app chrome)
- Azure AD auth, MSAL, ApiService

---

## Related Docs in This Folder

- [02-api-contracts.md](02-api-contracts.md) — every endpoint's request/response with examples
- [03-data-contracts.md](03-data-contracts.md) — exact fields read from / written to each store
- [diagrams/strts-current-architecture.png](diagrams/strts-current-architecture.png) — picture version of all of the above
- [diagrams/strts-current-architecture.mmd](diagrams/strts-current-architecture.mmd) — Mermaid source
