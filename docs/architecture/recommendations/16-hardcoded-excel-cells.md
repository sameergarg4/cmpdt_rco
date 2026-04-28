# 16 — Hard-coded Excel cell addresses

**Priority:** 🟡 **P2 — maintainability / data fragility**

---

## What's wrong

`generateexceldata` in [StRtsSimulationController.cs](../../../RequestManagement/API/RequestApi/Controllers/StRtsSimulationController.cs) writes values into the `StRtS_Simulation.xlsx` template **cell by cell by literal address**:

```csharp
input.Cell("B1").Value  = requestSDTExcel.projectBasicData.StoreName;
input.Cell("B2").Value  = requestSDTExcel.projectBasicData.Country;
input.Cell("B3").Value  = requestSDTExcel.projectBasicData.RetailerCompany;
...
input.Cell("B10").Value = requestSDTExcel.reqBaseInput.SOR_DimensioningYear_BY1;
input.Cell("C10").Value = requestSDTExcel.reqBaseInput.SOR_DimensioningYear_FY5;
... (hundreds of these)
```

The same pattern is used in `SDTRequestsController.GenarateExcelTemplate` (your active file).

## Why it matters

- If an admin inserts a row at the top of the template, **every cell below shifts** and all the assignments now point at the wrong cells. Silent corruption — the file still generates, with garbage in it.
- No way to see the mapping at a glance. Auditing "which form field writes to which Excel cell" means reading ~440 lines.
- Copying a section requires manually renumbering each cell.
- Diffs are noisy — renaming a field forces changes in dozens of lines.

## What to do

### Option 1 — Named ranges in the Excel template (lowest effort)

1. Open `StRtS_Simulation.xlsx` and mark each input cell with a **defined name** matching the DTO property (e.g. `StoreName`, `Country_B1`, `SOR_TurnOverTotal_BY1`).
2. Replace the cell-literal writes with:
   ```csharp
   workbook.NamedRange("StoreName").Ranges.First().Value = dto.projectBasicData.StoreName;
   ```
   Or via ClosedXML:
   ```csharp
   workbook.Cell("StoreName").Value = dto.projectBasicData.StoreName;
   ```
3. When someone edits the template, cell addresses can move — the code keeps working.

### Option 2 — Field → cell mapping table in config (medium effort)

Put the mapping in a JSON file checked in next to the template:

```jsonc
// strts-excel-map.json
{
  "Input": {
    "StoreName":                 "B1",
    "Country":                   "B2",
    "BusinessUnitCode":          "C6",
    "SOR_DimensioningYear_BY1":  "B10",
    "SOR_DimensioningYear_FY5":  "C10"
  }
}
```

Then:

```csharp
foreach (var (property, cell) in _excelMap["Input"])
    input.Cell(cell).Value = dto.GetValue(property);
```

The mapping becomes reviewable, diffable, test-able.

### Option 3 — Drop the template (highest effort, cleanest result)

Generate the Excel entirely from code using ClosedXML — no template blob required. You lose the admin-editable template but gain full control and typed safety.

## Verification

- Inserting a row in the template does not break existing generation.
- The file `strts-excel-map.json` (or the named ranges list) is the single source of truth for the mapping.
- Reviewer can answer "which cell does `BusinessUnitCode` write to?" in 5 seconds.
