# 15 — 574-line controller mixing persistence + calculation + Excel

**Priority:** 🟡 **P2 — maintainability**

---

## What's wrong

[StRtsSimulationController.cs](../../../RequestManagement/API/RequestApi/Controllers/StRtsSimulationController.cs) is a single 574-line controller with three unrelated responsibilities:

1. **Persistence** — save / list simulations (`savestrtssimulation`, `listofsavedBucodes`, helper around line 529-555)
2. **Excel generation** — download a template, populate hundreds of cells with ClosedXML, stream the result back (`generateexceldata` ~lines 77-520 — most of the file)
3. **Odd utilities** — `removeCommaAndconvert` string helper (~line 557), `testlogger`

The Excel generation method alone is **~440 lines** of `page.Cell("X##").Value = …` assignments with no abstraction.

## Why it matters

- No single-responsibility principle — any change in persistence risks breaking Excel generation and vice versa.
- The Excel logic is untestable without mocking blob storage.
- A reader cannot skim the file and understand what it does.
- The 440-line Excel method cannot be reviewed meaningfully in a PR.
- The odd side effect that `generateexceldata` may also save (see [#17](17-implicit-save-side-effect.md)) is easy to miss in such a large method.

## What to do

Split into **three separate classes** along the three responsibilities:

```
RequestApi/Features/StRts/
├── StRtsSimulationController.cs        (~80 lines — endpoints only)
├── IStRtsPersistence.cs                (Save, GetByBuCode, ListBuCodes)
├── StRtsPersistence.cs                 (Table Storage logic)
├── IStRtsExcelWriter.cs                (GenerateExcel(input, output) → Stream)
├── StRtsExcelWriter.cs                 (ClosedXML logic — isolated)
└── StRtsCellMap.cs                     (the field → cell address mapping table — see #16)
```

Controller becomes a thin HTTP layer:

```csharp
[HttpPost("savestrtssimulation")]
public Task<ActionResult<SaveResult>> Save(StRtsSimulation dto)
    => _persistence.SaveAsync(dto);

[HttpPost("generateexceldata")]
public async Task<ActionResult> GenerateExcel(StRtsSimulation dto)
{
    if (dto.IsSaved) await _persistence.SaveAsync(dto);   // ← still a side effect — see #17
    var stream = await _excelWriter.GenerateAsync(dto);
    return File(stream, "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
                "StRtS_Simulation.xlsx");
}
```

### Rules during refactor

- The controller should contain **no ClosedXML types**.
- The persistence class should contain **no Excel types**.
- All three should be unit-testable with in-memory fakes.

## Verification

- Each of the three new classes has at least one unit test.
- `StRtsSimulationController.cs` is < 150 lines.
- No `ClosedXML` or `WindowsAzure.Storage` namespace appears in the controller file.
