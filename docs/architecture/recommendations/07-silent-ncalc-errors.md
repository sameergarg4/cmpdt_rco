# 07 — Silent `"N/A"` on any NCalc exception

**Priority:** 🟠 **P1 — hides failures from users and from ops**

---

## What's wrong

[CalculationController.cs:1326-1347](../../../RequestManagement/API/RequestApi/Controllers/CalculationController.cs#L1326):

```csharp
catch (DivideByZeroException ex) { calResponse.ErrorMessage = ex.Message; calResponse.Value = "N/A"; return calResponse; }
catch (ArgumentException   ex)   { calResponse.ErrorMessage = ex.Message; calResponse.Value = "N/A"; return calResponse; }
catch (Exception           ex)   { calResponse.ErrorMessage = ex.Message; calResponse.Value = "N/A"; return calResponse; }
```

Any evaluation error — divide-by-zero, unbound variable, type mismatch, null reference inside a custom function, any exception at all — is swallowed and reported as the string `"N/A"`.

- No log entry.
- No telemetry.
- `ErrorMessage` is set on the response object but the controller never surfaces it to the client.
- The frontend just displays `"N/A"` in the output cell.

## Why it matters

- A broken formula looks identical to a formula that legitimately returns N/A for a valid business reason.
- Admins cannot tell that a formula they just edited is broken until a user reports a missing number.
- Ops cannot alert on calculation failures because there is no signal.
- The STRTS branch has multiple ways to produce `"N/A"`: missing tokens (see [#5](05-strts-missing-extractparams.md)), evaluation-order race (see [#6](06-interim-formula-order.md)), concurrent state corruption (see [#4](04-static-controller-state.md)) — and none of them leave a trace.

## What to do

### Minimum

Log every exception with the formula and the variable bindings:

```csharp
catch (Exception ex)
{
    _logger.LogWarning(ex,
        "Formula evaluation failed. Formula={Formula} ParamCount={Count} FirstNames={Names}",
        expression,
        _listModel.Count,
        string.Join(",", _listModel.Take(5).Select(p => p.Name)));

    calResponse.ErrorMessage = "Formula evaluation failed";   // generic message to client
    calResponse.Value        = "N/A";
    return calResponse;
}
```

### Better

Distinguish **business N/A** (e.g. divide by zero on an empty store — legitimate) from **broken formula** (unbound variable, type mismatch — always a bug):

- Return `{ value: "N/A", status: "CALC_NA" }` for business cases.
- Return `{ value: null,  status: "CALC_ERROR", errorCode: "UNBOUND_VARIABLE", field: "SRSpaceNeedInterim" }` for bugs.

Frontend can then render the two cases differently (grey "—" vs. red "Formula error — contact admin").

### Best

Add Application Insights custom metric `strts.calc.error` with the formula name as a dimension. Set up an alert: >5 errors in 10 min pages on-call.

## Verification

- Deliberately break one `IsStRtS = true` formula in a staging `CalculatedFieldData` row (e.g. change `*` to `***`).
- Call the calculate API.
- Confirm the log contains an error entry identifying the formula.
- Confirm the response differentiates this from a business N/A.
