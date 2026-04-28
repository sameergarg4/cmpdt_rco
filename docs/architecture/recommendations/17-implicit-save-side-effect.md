# 17 — Implicit save as side effect of `generateexceldata`

**Priority:** 🟠 **P1 — unexpected behaviour, data risk**

---

## What's wrong

[StRtsSimulationController.cs `generateexceldata`](../../../RequestManagement/API/RequestApi/Controllers/StRtsSimulationController.cs) inspects `simulationDataObj.IsSaved` and if true calls the save logic before generating the Excel:

```csharp
[HttpPost("generateexceldata")]
public async Task<IActionResult> GenerateExcel(StRtsSimulation dto)
{
    if (dto.IsSaved)
        await Savestrtssimulation(dto);   // ← side effect hidden in a "generate report" endpoint

    // ... ClosedXML population ...
    return File(stream, "...", "StRtS_Simulation.xlsx");
}
```

## Why it matters

- The endpoint name says **generate**, not **save**. A reader (or a new developer) will not expect it to mutate state.
- The frontend can trigger a write by toggling one boolean — the backend does not re-authorise, re-validate, or audit this write differently from the explicit save.
- If the Excel generation fails *after* the save succeeds, the user sees an error and may re-submit, causing duplicate logic runs and stale output-vs-input combinations.
- Makes the endpoint non-idempotent: clicking "Download Excel" twice with `IsSaved=true` writes twice.

## What to do

### Minimum

1. Remove the side effect from `generateexceldata`. It should only **read** and **render**.
2. If the frontend wants "save and download", it should call `POST savestrtssimulation` then `POST generateexceldata` explicitly.

### If you really want one-button "save and download"

Introduce a dedicated endpoint with an explicit name:

```csharp
[HttpPost("saveandgenerateexcel")]
public async Task<IActionResult> SaveAndExcel(StRtsSimulation dto)
{
    await _persistence.SaveAsync(dto);
    var stream = await _excelWriter.GenerateAsync(dto);
    return File(stream, "...", "StRtS_Simulation.xlsx");
}
```

Now the semantics are obvious from the name, and the "generate only" path remains pure.

### Frontend change

- [capacity-assessment.component.ts](../../../MainUIApp/MainUIApp/ClientApp/src/app/layout/capacity-assessment/capacity-assessment.component.ts) currently sets `IsSaved` depending on a UI toggle. Replace with two explicit buttons: **Save** and **Download Excel**, and one combined **Save & Download** if needed.

## Verification

- Call `POST generateexceldata` with `IsSaved = true` → Table Storage **does not** change.
- Call `POST savestrtssimulation` followed by `POST generateexceldata` → both behave as named; single save, single Excel.
