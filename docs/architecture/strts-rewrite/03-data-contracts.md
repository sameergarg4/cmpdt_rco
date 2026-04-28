# StRtS — Data Contracts (What it Reads / What it Writes)

Exact picture of every data store StRtS touches, the fields it reads, and the fields it writes.

---

## Reads

| # | Store | Object | Accessed by | Fields Read | Purpose |
|---|---|---|---|---|---|
| R1 | Azure Table Storage `StRtsSimulation` (PK=`STRTS`) | **All rows** | `GET listofsavedBucodes` → `StRtsSimulationService.GetList()` | `BusinessUnitCode` | Build distinct dropdown |
| R2 | Azure Table Storage `StRtsSimulation` | **Row by BU code** | `POST savestrtssimulation` (for update-vs-insert check), `POST generateexceldata` (to merge before Excel) | All entity fields | Upsert + Excel |
| R3 | Azure Table Storage `CalculatedFieldData` | Rows where `IsStRtS == true` | `POST /api/calculation/result` (STRTS branch) | `FieldName`, `Formula`, `OutputType`, `Unit`, `Sequence` | Interim calculation rules |
| R4 | Azure Table Storage `CalculationFormulas` | Rows where `OutputType == "STRTS"` | `POST /api/calculation/result` | `FieldName`, `Formula`, `Unit` | Output calculation rules |
| R5 | Azure Table Storage `ParameterAreaData`, `SplitShareData`, `StorageVolumeSpaceParams` | Rows referenced by STRTS formulas | `POST /api/calculation/result` | Various lookup values | Inputs to NCalc expressions |
| R6 | Azure Blob `user-files/StRtS_Simulation.xlsx` | Full blob | `POST generateexceldata` | — | Excel template |
| R7 | Azure SQL `RequestorxCountry` | All rows (filtered) | `GET countries/cities/getBuCodes` (shared endpoints) | `Country`, `City`, `BUCode`, `UserId` | Dropdown population |

---

## Writes

| # | Store | Object | Written by | Fields Written | Notes |
|---|---|---|---|---|---|
| W1 | Azure Table Storage `StRtsSimulation` | One row per `BusinessUnitCode` | `POST savestrtssimulation` | `PartitionKey="STRTS"`, `RowKey=Guid`, `Country`, `City`, `BusinessUnitCode`, `CMPFormat`, `DataValidForFY`, `InputData` (JSON string), `OutputData` (JSON string), timestamps | Upsert — matches on `BusinessUnitCode`. JSON strings are **not queryable** inside Table Storage. |
| W2 | Azure Table Storage `StRtsSimulation` | Same row | `POST generateexceldata` (when `IsSaved=true`) | Same | Side-effect save before Excel generation |
| W3 | HTTP response stream | `.xlsx` file | `POST generateexceldata` | Populated workbook (see cell map below) | Stream-only — the blob is **not modified** |
| W4 | Azure SQL `RequestorxCountry` | New city row | `POST /api/requestorcountrymapping/addnewcity` (shared) | `Country`, `City`, `UserId`, `CreatedOn` | Only when user adds missing city |

---

## The `StRtsSimulation` Row (detail)

| Column | Type | Example | Notes |
|---|---|---|---|
| `PartitionKey` | string | `"STRTS"` | Hard-coded — all rows share one partition (scale ceiling ~2k req/s; adequate today). |
| `RowKey` | string (GUID) | `"a9f2…"` | Generated on insert. |
| `Country` | string | `"SE"` | |
| `City` | string | `"Älmhult"` | |
| `BusinessUnitCode` | string | `"080"` | Logical key — upsert matches on this. |
| `CMPFormat` | string | `"Meeting Place"` | |
| `DataValidForFY` | string | `"FY25"` | |
| `InputData` | string | `"{\"rangeSR_Ar0001\":\"12\",…}"` | **Serialised JSON** — up to ~150 fields. Opaque to the database. |
| `OutputData` | string | `"{\"SRSpaceNeed\":\"312.5\",…}"` | **Serialised JSON** — ~80 output fields. |
| `Timestamp` | DateTime | auto | Table Storage built-in. |
| `ETag` | string | auto | Table Storage built-in. |

> **Rewrite flag:** storing two large JSON blobs in a TableEntity means:
> - You cannot query by input field values (e.g. "find all simulations where `spaceSR_Ar0001 > 100`").
> - Schema changes in the UI silently pollute old rows.
> - No referential integrity with `CalculatedFieldData`.

---

## Excel Cell Map (abridged)

The `generateexceldata` method writes **hundreds** of individual cells. High-level mapping:

### Worksheet `StRtS Input`
| Cell(s) | Source field | Meaning |
|---|---|---|
| `C4` | `Country` | |
| `H4` | `City` | |
| `C6` | `BusinessUnitCode` | |
| `H6` | `CMPFormat` | |
| `C8` | `DataValidForFY` | |
| `C14:H14` | `rangeSR_Ar0001..0006` | SR ranges by area |
| `C16:H16` | `rangeMH_Ar0001..0006` | MH ranges by area |
| `C21:H112` | `spaceSR_*`, `spaceMH_*`, `storage*`, `warehouse*` | ~90-row detail grid mirroring the form |

### Worksheet `StRtS Output`
| Cell(s) | Source field | Meaning |
|---|---|---|
| `B3` | `SRSpaceNeed` | Total SR space need (sqm) |
| `B5` | `MHSpaceNeed` | Total MH space need |
| `B7` | `SSSpaceNeed` | Self-Serve space need |
| `B9` | `WHSpaceNeed` | Warehouse space need |
| `D3:J80` | Per-area breakdowns | Output calculation grid |

*(Full cell list is encoded in the body of `generateexceldata` — approximately lines 77-520 of `StRtsSimulationController.cs`.)*

---

## Data Volume (rough, from current prod behaviour)

| Metric | Value |
|---|---|
| Rows in `StRtsSimulation` | 10s–100s (one per active BU code) |
| Avg row size | ~40 KB (JSON blobs dominate) |
| `CalculatedFieldData IsStRtS=true` rows | ~150 formula rows |
| `CalculationFormulas OutputType=STRTS` rows | ~80 output rows |
| Excel template size | ~200 KB |
| Excel render time | ~1–3 s (mostly NCalc + cell writes) |

---

## Data-Integrity Gaps (for the rewrite)

1. **No FK between `StRtsSimulation.BusinessUnitCode` and `RequestorxCountry.BUCode`.** Nothing prevents saving a simulation for a BU code that doesn't exist.
2. **No version field on `CalculatedFieldData`.** If a formula row is edited, every historical `OutputData` blob becomes inconsistent with the current rules.
3. **No audit trail** of who saved what, when. Only the Table Storage `Timestamp` (last-write-wins).
4. **Concurrency:** two users editing the same BU code will overwrite each other (no ETag check in `AddorUpdateItemAsync`).
5. **No soft delete** — rows can only be updated in place.
