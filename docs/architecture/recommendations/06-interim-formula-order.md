# 06 — Interim formula evaluation order is table-scan, not SeqNumber

**Priority:** 🟠 **P1 — latent correctness bug**

---

## What's wrong

In the STRTS branch ([CalculationController.cs:1186](../../../RequestManagement/API/RequestApi/Controllers/CalculationController.cs#L1186)):

```csharp
var interimFieldStrts = _listMasterCalculatedFields
    .Where(x => x.IsStRtS)
    .ToList();          // ← no OrderBy

interimFieldStrts.ForEach(y =>
{
    var result = EvaluateExpression(y.Formula);
    _listModel.Add(new TemplateModel { Name = y.ControlName, Value = ..., Type = "decimal" });
});
```

The order the rows come back in is the order **Azure Table Storage** happens to return them — primarily by `(PartitionKey, RowKey)`. `RowKey` is a GUID, so the order is effectively random.

The `CalculatedFieldDataEntity` has a `SeqNumber` column specifically for this — but it is **not used** in the STRTS branch.

## Why it matters

Interim formulas append their results back into `_listModel` so later interim formulas (and the output formulas) can reference them. Example:

```
Row A: ControlName = "StepOne",  Formula = "[TurnoverThroughStore] * 0.5"
Row B: ControlName = "StepTwo",  Formula = "[StepOne] + 10"
```

If Row B is evaluated **before** Row A, `[StepOne]` is unbound → NCalc throws → result is `"N/A"`.

Because `RowKey` is a GUID, the failure is **non-deterministic**:
- Works fine in dev when data is small.
- Breaks unpredictably in prod after a seed reload or when a new formula row is inserted.

## What to do

Order by `SeqNumber`:

```csharp
var interimFieldStrts = _listMasterCalculatedFields
    .Where(x => x.IsStRtS)
    .OrderBy(x => x.SeqNumber)
    .ThenBy(x => x.ControlName)    // tiebreak so the order is stable
    .ToList();
```

Apply the same `OrderBy(x => x.SeqNumber)` in every branch that iterates formulas — some already do, some don't.

### Better

Build a **dependency graph** at startup / on admin save, topologically sort it, and fail loudly if a cycle or a missing reference is detected. The admin UI's `validate` endpoint already parses `[...]` tokens — reuse that to construct the graph.

## Verification

- Add two interim formulas where row B depends on row A; give B a lower `SeqNumber` than A; call the API; assert B returns `"N/A"` (proves the ordering is currently random).
- Apply the fix; same test should return a number.
