# 04 — Static mutable state on controllers (thread-safety)

**Priority:** 🔴 **P0 — can corrupt results under concurrent load**

---

## What's wrong

[CalculationController.cs:33-66](../../../RequestManagement/API/RequestApi/Controllers/CalculationController.cs#L33) declares **`public static`** collections on a controller:

```csharp
public static List<ParameterAreaEntity> _listParamArea = new();
public static IList<StorageVolumeSpaceParamsEntity> _listStorageParams = new();
public static List<SplitShareDataEntity> _listSplitShare = new();
public static List<MasterTableEntity> _listRooms = new();
public static IList<CalculatedFieldDataEntity> _listMasterCalculatedFields = new();
public static IList<CalculatedFieldDataEntity> _listCalculatedFieldValues = new();
public static IList<CalculationFormulaTableEntity> _activeops = new();
```

And inside `GetCalculations(...)` these are **assigned** on every request:

```csharp
_listMasterCalculatedFields = await _calcualtedFieldService.GetListAsync(_pkCalculatedField);
_activeops                  = await _templateDataService.GetActiveCalculations(_pkFUNOutputs);
_listModel                  = calculationReq.Model;   // instance field, same problem
```

The STRTS branch then **mutates `_listModel`** by appending interim results (line 1194):

```csharp
_listModel.Add(new TemplateModel { Name = y.ControlName, Value = result.Value, Type = "decimal" });
```

## Why it matters

ASP.NET Core serves requests concurrently on the thread pool. `static` state is **shared across all requests in the process**.

Scenario:
1. Request A for BU code `080` starts, loads its 150 interim results into `_listModel`.
2. Request B for BU code `123` arrives while A is still evaluating Pass 2.
3. Request B reassigns `_listModel = calculationReq.Model` — blowing away A's interim results.
4. Request A's Pass 2 now evaluates formulas against B's inputs + whatever interim results survived the reassignment.

Symptoms:
- Intermittent wrong numbers.
- "N/A" results on formulas that work fine under single-user load.
- Reproducible only when concurrency is high enough.

Because the code has **no locking**, no `ThreadLocal`, no `AsyncLocal`, and no request-scoped service, **every concurrent calculation is a race**.

## What to do

1. Make these fields **instance** (non-static) and initialise them inside `GetCalculations` as **local variables**, not fields.
2. Register the calculation logic as a **scoped** service (one instance per request) and move the state into it.

Minimal fix (inside the method):
```csharp
public async Task<ActionResult<IEnumerable<CalculationOutputResponse>>> GetCalculations(CalculationRequest req)
{
    // Local per-request state — no sharing across requests
    var splitShare   = await _splitShareDataService.GetActiveList(_pkSplitShare);
    var paramArea    = await _parameterAreaService.GetActiveData(_pkParameterArea);
    var storage      = await _storageVolumeSpaceService.GetList();
    var newStorage   = await _newStorageVolumeSpaceService.GetList();
    var fields       = await _calcualtedFieldService.GetListAsync(_pkCalculatedField);
    var activeOps    = await _templateDataService.GetActiveCalculations(_pkFUNOutputs);

    var ctx = new CalculationContext(req.Model, fields, activeOps, splitShare, paramArea, storage, newStorage);
    return CalculationEngine.Evaluate(ctx, req.FormulaType).ToList();
}
```

Better — introduce a `CalculationEngine` class (DI-registered as **`AddScoped`**) that owns all state and is constructed fresh per request.

## Verification

- Load test: 20 concurrent clients sending different `model` payloads → assert each response matches what the same payload returns in isolation.
- Use [xUnit.net concurrent test collections](https://xunit.net/docs/running-tests-in-parallel) to reproduce the race in a test before fixing.
