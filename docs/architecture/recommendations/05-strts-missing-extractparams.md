# 05 — STRTS branch silently skips `extractParams`

**Priority:** 🟠 **P1 — silent correctness bug in formulas**

---

## What's wrong

Every other branch of `GetCalculations` in [CalculationController.cs](../../../RequestManagement/API/RequestApi/Controllers/CalculationController.cs) calls `extractParams(formula)` before evaluating, for example:

```csharp
if (op.Formula.Contains("Param") || op.Formula.Contains("Split") || op.Formula.Contains("SVSP"))
    extractParams(op.Formula);
```

`extractParams` walks the formula for `[#Param#...]`, `[#Split#...]`, `[#SVSP#...]` tokens and pushes their resolved values into `_listModel` so NCalc can bind them.

**The STRTS branch at line 1186 does not call `extractParams`.**

```csharp
else if (calculationReq.FormulaType == "STRTS")
{
    var interimFieldStrts = _listMasterCalculatedFields.Where(x => x.IsStRtS).ToList();
    interimFieldStrts.ForEach(y =>
    {
        var result = EvaluateExpression(y.Formula);  // ← no extractParams call
        ...
    });
    var addlFields = _activeops.Where(x => x.OutputType == "STRTS").ToList();
    addlFields.ForEach(filed =>
    {
        var result = EvaluateExpression(filed.Formula);  // ← no extractParams call
        ...
    });
}
```

## Why it matters

- Any StRtS formula that references `[#Param#...]`, `[#Split#...]`, or `[#SVSP#...]` tokens will have an **unbound variable** at evaluation time.
- NCalc throws → `EvaluateExpression` catches → returns `Value = "N/A"`.
- No error surfaces to the user; the field silently becomes `"N/A"` in the output grid.
- The admin UI (Master Data Administration) does **not** prevent editors from typing these tokens into StRtS formulas.

## What to do

Add the same `extractParams` calls to the STRTS branch:

```csharp
else if (calculationReq.FormulaType == "STRTS")
{
    var interimFieldStrts = _listMasterCalculatedFields.Where(x => x.IsStRtS).ToList();
    interimFieldStrts.ForEach(y =>
    {
        if (y.Formula != null &&
           (y.Formula.Contains("Param") || y.Formula.Contains("Split") || y.Formula.Contains("SVSP")))
            extractParams(y.Formula);

        var result = EvaluateExpression(y.Formula);
        _listModel.Add(new TemplateModel
        {
            Name  = y.ControlName,
            Value = result.Value?.ToString() == "N/A" ? "0" : result.Value?.ToString(),
            Type  = "decimal"
        });
    });

    var addlFields = _activeops.Where(x => x.OutputType == "STRTS").ToList();
    addlFields.ForEach(filed =>
    {
        if (filed.Formula != null &&
           (filed.Formula.Contains("Param") || filed.Formula.Contains("Split") || filed.Formula.Contains("SVSP")))
            extractParams(filed.Formula);

        var result = EvaluateExpression(filed.Formula);
        result.LabelName  = filed.Name;
        result.Unit       = filed.Unit;
        result.OutputType = "STRTS";
        calcResponse.Add(result);
    });
}
```

Better: refactor so that `EvaluateExpression` itself detects tokens and resolves them — no branch needs to remember to call `extractParams`.

Best: get rid of the string-token convention entirely and pass structured parameters (see [#08 Formulas-as-data](08-formulas-as-data.md)).

## Verification

- Write a characterisation test: take a current StRtS input set, call the API, snapshot the output.
- Add a StRtS formula row that uses `[#Split#...]`, call the API, assert the result is a number (not `"N/A"`).
