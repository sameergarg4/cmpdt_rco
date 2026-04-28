# StRtS — Calculation Flow (Click "Calculate" → Result)

This document traces **exactly** what happens from the moment the user clicks **Calculate** on the Capacity Assessment page, including every Azure Table Storage table the calculation reads, every piece of code that runs, and how the result gets back to the UI.

---

## Diagram

![StRtS calculation flow](diagrams/strts-calculation-flow.png)

Source: [diagrams/strts-calculation-flow.mmd](diagrams/strts-calculation-flow.mmd)

---

## 0. TL;DR

```
Click "Calculate"
   │
   ▼  (HTTP POST, ~150 params in body)
POST /api/calculation/result   { formulaType: "STRTS", model: [...] }
   │
   ▼
CalculationController.GetCalculations(...)
   │
   ├── Loads 6 Azure Table Storage tables once per request
   │      • CalculatedFieldData      (filter IsStRtS=true)  → interim formulas
   │      • CalculationFormulas      (filter OutputType=STRTS) → output formulas
   │      • ParameterAreaData        (look-ups in formulas)
   │      • SplitShareData           (look-ups in formulas)
   │      • StorageVolumeSpaceParams (look-ups in formulas)
   │      • NewStorageVolumeSpaceParams (look-ups in formulas)
   │
   ├── STRTS branch (line 1186)
   │      1. Evaluate every interim formula via NCalc.
   │         Append each result back into _listModel as {ControlName, value, "decimal"}
   │         so later formulas can reference it.
   │      2. Evaluate every output formula via NCalc.
   │         Wrap each in a CalculationOutputResponse and append to calcResponse.
   │
   ▼
Return IList<CalculationOutputResponse>  [{labelName, value, unit, outputType:"STRTS"}]
   │
   ▼
capacity-assessment.component.ts .subscribe() — reads labelled values, fills output grid.
```

No database writes happen during Calculate. All writes are deferred to the **Save** and **Generate Excel** endpoints.

---

## 1. Entry Point

### 1.1 Frontend trigger

[MainUIApp/MainUIApp/ClientApp/src/app/layout/capacity-assessment/capacity-assessment.component.html:696](../../../MainUIApp/MainUIApp/ClientApp/src/app/layout/capacity-assessment/capacity-assessment.component.html#L696)

```html
<button ... (click)="calculate(1)">
  <span class="btn__label">Calculate</span>
</button>
```

### 1.2 `calculate(index)` — the payload builder

[capacity-assessment.component.ts:956](../../../MainUIApp/MainUIApp/ClientApp/src/app/layout/capacity-assessment/capacity-assessment.component.ts#L956)

- Validates required fields (country, city, BU code, CMP format, FY).
- Pushes approximately **150** entries into `this.parmas`:

  ```ts
  this.parmas.push({
    type: "strtsdecimal",
    name: "TurnoverThroughStore",
    value: this.capacityForm.value.turnoverPerYear1.toString()
  });
  // ...repeat ~150 times for every range/space/volume/warehouse field
  ```

- Wraps and POSTs:

  ```ts
  let strtsObj = {
    model: this.parmas,
    name: "",
    formulaType: "STRTS",
    functionName: "",
    componentName: "",
    functionOptionName: ""
  };
  this.httpService.post(this.get_calfunction_result, strtsObj).subscribe(data => { ... });
  ```

  Where `get_calfunction_result` (line 280) = `environment.requestmanagement_api_url + "api/calculation/result"`.

---

## 2. Backend Entry — `POST /api/calculation/result`

[RequestManagement/API/RequestApi/Controllers/CalculationController.cs](../../../RequestManagement/API/RequestApi/Controllers/CalculationController.cs)

Method: `GetCalculations(CalculationRequest calculationReq)` at line 946.

### 2.1 Tables loaded on every request (lines 950-956)

```csharp
_listSplitShare               = await _splitShareDataService.GetActiveList(_pkSplitShare);
_listParamArea                = await _parameterAreaService.GetActiveData(_pkParameterArea);
var rooms                     = await _masterDataService.GetListAsyncByPk(_pkRooms);
_listStorageParams            = await _storageVolumeSpaceService.GetList();
_listNewStorageParams         = await _newStorageVolumeSpaceService.GetList();
_listMasterCalculatedFields   = await _calcualtedFieldService.GetListAsync(_pkCalculatedField);
_activeops                    = await _templateDataService.GetActiveCalculations(_pkFUNOutputs);
```

`_listModel = calculationReq.Model` — the ~150 parameter values the SPA posted.

### 2.2 Router — `FormulaType` switch

StRtS goes through the **`"STRTS"`** branch at line 1186:

```csharp
else if (calculationReq.FormulaType == "STRTS")
{
    // ── Step A ── interim formulas
    var interimFieldStrts = _listMasterCalculatedFields.Where(x => x.IsStRtS).ToList();
    interimFieldStrts.ForEach(y =>
    {
        var result = EvaluateExpression(y.Formula);
        _listModel.Add(new TemplateModel {
            Name  = y.ControlName,
            Value = ((result.Value.ToString() == "N/A") ? "0" : result.Value.ToString()),
            Type  = "decimal"
        });
    });

    // ── Step B ── output formulas
    var addlFields = _activeops.Where(x => x.OutputType == "STRTS").ToList();
    addlFields.ForEach(filed =>
    {
        var result = EvaluateExpression(filed.Formula);
        result.LabelName  = filed.Name;
        result.Unit       = filed.Unit;
        result.OutputType = "STRTS";
        calcResponse.Add(result);
    });
}
return calcResponse.ToList();
```

### 2.3 `EvaluateExpression(string expression)` — the NCalc engine (line 1219)

1. Strips `[`, `]`, `#` from the formula string.
2. Creates `new NCalc.Expression(formula)`.
3. For every item in `_listModel`, binds it as a typed parameter:

   | Type tag | Bound as |
   |---|---|
   | `integer` | `Convert.ToInt64(value)` |
   | `decimal`, `percentage`, `split`, `svsp`, `param`, `cf`, `radio`, `strtsdecimal` | `Convert.ToDecimal(value)` |
   | anything else | raw string |

4. Registers three custom functions:
   - `Ceiling(x, step)` — round-up-to-multiple
   - `Round(x, places)` — banker's round
   - `IfError(a, b)` — returns `b` if `a` is `NaN`/`Infinity`/throws
5. Calls `exp.Evaluate()`.
6. On `DivideByZeroException`, `ArgumentException`, or any exception → returns `Value = "N/A"`.

---

## 3. Azure Table Storage — What the Calculation Reads

All tables live in the storage account configured by `appsettings.json > StorageConnection` (prod = `weucmpazstorage`). They are accessed through `ICloudTableManager` which uses the legacy `Microsoft.WindowsAzure.Storage` SDK.

### 3.1 `CalculatedFieldData` — **interim StRtS formulas**

Registered in DI via:
```csharp
_calcualtedFieldService = calculatedFieldService("CalculatedFieldData");
```

Loaded for StRtS via `PartitionKey == "CFIELD"` (constant `_pkCalculatedField`) and then filtered by `IsStRtS == true`.

Entity — [Core/Data/CalculatedFieldDataEntity.cs](../../../RequestManagement/API/RequestApi/Core/Data/CalculatedFieldDataEntity.cs):

| Column | Type | Used by StRtS for | Example |
|---|---|---|---|
| `PartitionKey` | string | Always `"CFIELD"` | `"CFIELD"` |
| `RowKey` | string | GUID | `"9b3f…"` |
| `Name` | string | Display name | `"SR Space Need (interim)"` |
| `ControlName` | string | **Variable name used inside formulas** | `"SRSpaceNeedInterim"` |
| `Formula` | string | The NCalc expression | `"[TurnoverThroughStore] * [SRCoefficient] / 1000"` |
| `IsStRtS` | bool | **Filter flag — only IsStRtS=true are used for STRTS branch** | `true` |
| `IsAdditional` | bool | Used by ADDLOP branch (not StRtS) | `false` |
| `IsPortable` | bool | Used by PORTABLE branch (not StRtS) | `false` |
| `ParentCalculatedFieldId` | string | Chain to parent field (rarely used for StRtS) | `null` |
| `SeqNumber` | double | Evaluation order hint | `12.0` |
| `Unit` | string | Output unit | `"sqm"` |
| `Active` | bool | If false → excluded | `true` |

StRtS currently has **~150 rows** with `IsStRtS = true`. Each produces one *interim* value that is pushed back into `_listModel` so it can be referenced by name in later formulas.

### 3.2 `CalculationFormulas` — **output StRtS formulas**

Registered in DI via:
```csharp
_templateDataService = templateDataService("CalculationFormulas");
```

Loaded via `GetActiveCalculations("FUNOP")` — the active-only query returns rows whose `Active == true` for `PartitionKey == "FUNOP"` (constant `_pkFUNOutputs`). Then filtered by `OutputType == "STRTS"`.

Entity — [Core/Data/CalculationFormulaTableEntity.cs](../../../RequestManagement/API/RequestApi/Core/Data/CalculationFormulaTableEntity.cs):

| Column | Used by StRtS for |
|---|---|
| `PartitionKey` | Always `"FUNOP"` |
| `RowKey` | GUID |
| `Name` | The **label** returned to the SPA (e.g. `SRSpaceNeed`) — SPA does `data.filter(x => x.labelName === "SRSpaceNeed")` |
| `Formula` | NCalc expression evaluated via `EvaluateExpression` |
| `Unit` | `"sqm"`, `"%"`, `"pcs"` etc. |
| `OutputType` | **Must be `"STRTS"` for StRtS.** Other values (`TOPFLD`, `MAXOCC`, `PRKSIM`, `PORTABLEFIELD`, ...) drive other tools' branches |
| `Active` | Only active rows are returned by the service method |

StRtS currently has **~80 rows** with `OutputType = "STRTS"`. Each one becomes one item in the response array the SPA reads.

### 3.3 `ParameterAreaData` — area coefficients (optional look-up)

Registered: `_parameterAreaService = parameterAreaService("ParameterAreaData");`
Partition key: `"PARAMS"` (constant `_pkParameterArea`).

Entity — [Core/Data/ParameterAreaEntity.cs](../../../RequestManagement/API/RequestApi/Core/Data/ParameterAreaEntity.cs):

| Column | Meaning |
|---|---|
| `ParameterAreaName` | e.g. `"Showroom"`, `"Markethall"` |
| `RSSQM3One`, `RSSQM3Two` | Presented-space coefficients |
| `RangeDefault`, `RangeRedMax`, `RangeRed1`, `RangeRed2` | Range reduction factors |
| `MaxDensity1`, `MaxDensity2` | Max-density thresholds |
| `Art2m2limit` | Article-per-m² limit |

Referenced from formulas via tokens like `[#Param#RSSQM3One#Showroom]`. The helper `extractParams(formula)` pulls the token apart (`split("#")[1]` = column name, `split("#")[2]` = ParameterAreaName) and pushes the value into `_listModel` as `type = "param"` before evaluation.

### 3.4 `SplitShareData` — split/share percentages (optional look-up)

Registered: `_splitShareDataService = splitShareDataService("SplitShareData");`
Partition key: `"SPLIT"` (constant `_pkSplitShare`).

Entity — [Core/Data/SplitShareDataEntity.cs](../../../RequestManagement/API/RequestApi/Core/Data/SplitShareDataEntity.cs):

| Column | Meaning |
|---|---|
| `ComponentName`, `RoomName`, `RoomNumber` | Which room/component this split applies to |
| `SplitGlobal` | Share used when no glass-house |
| `SplitGlobalwithGlasshouse` | Share used with glass-house |

Referenced via `[#Split#<RoomNumber>#WGH]` (without glass-house) or `[#Split#<RoomNumber>#GH]`.

### 3.5 `StorageVolumeSpaceParams` + `NewStorageVolumeSpaceParams` — volume coefficients

Registered:
```csharp
_storageVolumeSpaceService    = StorageVolumeSpaceService("StorageVolumeSpaceParams");
_newStorageVolumeSpaceService = NewStorageVolumeSpaceService("NewStorageVolumeSpaceParams");
```

Entity — [Core/Data/StorageVolumeSpaceParamsEntity.cs](../../../RequestManagement/API/RequestApi/Core/Data/StorageVolumeSpaceParamsEntity.cs):

| Column | Meaning |
|---|---|
| `Location1`, `Location2` | Warehouse location coefficients |
| `StorageM3One`, `StorageM3Two` | Storage-per-m³ factors |
| `BufferUtilizationRate` | Buffer coefficient |
| `Forklift`, `NoForklift` | Aisle coefficients |

`NewStorageVolumeSpaceParams` stores its values as a JSON array in a single column (`ParameterValue`) — deserialized into `List<StorageVolumnItem>` at read time.

Referenced via `[#SVSP#<key>#<rowKey>]`.

### 3.6 `MasterDataConfigurations` (rooms) — loaded but not used by the STRTS branch

Loaded at line 952 for other branches (`OUTPUT`, `ROOMCAL`). The STRTS branch does not dereference it, but the load happens regardless — a known inefficiency the rewrite should address.

---

## 4. Parameter Token Conventions

The `Formula` column is plain text written by admins in the Master Data UI. The formula can contain three kinds of tokens that are **not** passed from the SPA but are **resolved server-side** by the helper `extractParams(formula)`:

| Token pattern | Means | Resolved from |
|---|---|---|
| `[#Param#<column>#<ParameterAreaName>]` | Pull a coefficient from `ParameterAreaData` | `_listParamArea` |
| `[#Split#<RoomNumber>#<WGH\|GH>]` | Pull a split percentage from `SplitShareData` | `_listSplitShare` |
| `[#SVSP#<itemKey>#<rowKey>]` | Pull a storage-volume coefficient | `_listNewStorageParams` |
| `[<name>]` | Just a variable — resolved from the `_listModel` the SPA sent | Frontend payload |

`extractParams` walks the string, and for each token it finds it **appends** a `TemplateModel` to `_listModel` with the right `Type` tag (`param`, `split`, `svsp`) so `EvaluateExpression` binds it like a regular NCalc variable.

> **Note:** the STRTS branch itself does **not** currently call `extractParams` (unlike the OUTPUT/ADDLOP/ROOMCAL branches that do). This means StRtS formulas that reference `[#Param#…]`/`[#Split#…]`/`[#SVSP#…]` tokens will fail to bind and return `"N/A"`. If the rewrite needs those look-ups to work in StRtS, this is a behaviour gap to fix.

---

## 5. Formula Evaluation Order

The two-pass structure matters:

1. **Pass 1 — interim** (`_listMasterCalculatedFields.Where(x => x.IsStRtS)`)
   - Evaluates each interim formula.
   - **Pushes the result back into `_listModel`** keyed by `ControlName`.
   - This means later interim formulas — and the output formulas in Pass 2 — can use `[SRSpaceNeedInterim]` as a regular variable.
   - Order comes from `GetListAsync` (Table Storage default order by `PartitionKey`/`RowKey`) — **not** `SeqNumber`. This is a latent bug if an interim formula depends on another interim formula that is evaluated after it.

2. **Pass 2 — output** (`_activeops.Where(x => x.OutputType == "STRTS")`)
   - Evaluates each output formula.
   - Result is **not** pushed back into `_listModel`; it is directly appended to `calcResponse` as a `CalculationOutputResponse`.

---

## 6. Response Shape

Each item in the response is a `CalculationOutputResponse`:

```jsonc
{
  "labelName":      "SRSpaceNeed",   // from CalculationFormulas.Name — the SPA keys off this
  "value":          "312.5",          // NCalc result (or "N/A" on error)
  "unit":           "sqm",
  "outputType":     "STRTS",
  "displayName":    "SRSpaceNeed",
  "outputLabelName":"SRSpaceNeed"
}
```

The SPA consumes these via `data.filter(x => x.labelName === "<key>")[0].value` — see [capacity-assessment.component.ts:1432](../../../MainUIApp/MainUIApp/ClientApp/src/app/layout/capacity-assessment/capacity-assessment.component.ts#L1432) onward.

---

## 7. Full File Map

| Layer | File | Lines | Role in Calculate |
|---|---|---|---|
| Frontend | [capacity-assessment.component.html](../../../MainUIApp/MainUIApp/ClientApp/src/app/layout/capacity-assessment/capacity-assessment.component.html#L696) | 696 | Button `(click)="calculate(1)"` |
| Frontend | [capacity-assessment.component.ts](../../../MainUIApp/MainUIApp/ClientApp/src/app/layout/capacity-assessment/capacity-assessment.component.ts#L956) | 956-1426 | Builds payload, POSTs, consumes result |
| Frontend | same file | 852-920 | Local `calculateRangeShowroom` / `calculateRangeMarkethall` for display-only totals (not real calc) |
| Backend | [CalculationController.cs](../../../RequestManagement/API/RequestApi/Controllers/CalculationController.cs#L946) | 946-957 | Loads all 6 Table Storage tables |
| Backend | same file | 1186-1213 | STRTS branch |
| Backend | same file | 1219-1347 | `EvaluateExpression` (NCalc + custom fns + exception handling) |
| Backend | same file | 1434-1478 | `extractParams` (used by other branches; **not by STRTS**) |
| Backend | [CalculatedFieldService.cs](../../../RequestManagement/API/RequestApi/Services/CalculatedFieldService.cs) | full | Reads `CalculatedFieldData` via `CloudTableManager.GetAll` |
| Backend | [CalculationFormulaService.cs](../../../RequestManagement/API/RequestApi/Services/CalculationFormulaService.cs) | full | Reads `CalculationFormulas` via `GetAllActiveData` |
| Backend | [CloudTableManager.cs](../../../RequestManagement/API/RequestApi/Core/Data/CloudTableManager.cs) | full | Generic Azure Table Storage wrapper (legacy SDK) |
| Entities | [CalculatedFieldDataEntity.cs](../../../RequestManagement/API/RequestApi/Core/Data/CalculatedFieldDataEntity.cs) | full | Maps `CalculatedFieldData` columns |
| Entities | [CalculationFormulaTableEntity.cs](../../../RequestManagement/API/RequestApi/Core/Data/CalculationFormulaTableEntity.cs) | full | Maps `CalculationFormulas` columns |
| Entities | [ParameterAreaEntity.cs](../../../RequestManagement/API/RequestApi/Core/Data/ParameterAreaEntity.cs) | full | Maps `ParameterAreaData` columns |
| Entities | [SplitShareDataEntity.cs](../../../RequestManagement/API/RequestApi/Core/Data/SplitShareDataEntity.cs) | full | Maps `SplitShareData` columns |
| Entities | [StorageVolumeSpaceParamsEntity.cs](../../../RequestManagement/API/RequestApi/Core/Data/StorageVolumeSpaceParamsEntity.cs) | full | Maps `StorageVolumeSpaceParams` columns |
| DI | [Program.cs](../../../RequestManagement/API/RequestApi/Program.cs) / [Startup.cs](../../../RequestManagement/API/RequestApi/Startup.cs) | — | Factory bindings of service → table name |
| Config | [appsettings.json](../../../RequestManagement/API/RequestApi/appsettings.json) | 31-32 | Storage connection string |
| Data | Azure Table `CalculatedFieldData` (PK `CFIELD`) | — | Interim formulas (`IsStRtS=true`) |
| Data | Azure Table `CalculationFormulas` (PK `FUNOP`) | — | Output formulas (`OutputType="STRTS"`) |
| Data | Azure Table `ParameterAreaData` (PK `PARAMS`) | — | Coefficients |
| Data | Azure Table `SplitShareData` (PK `SPLIT`) | — | Split/share % |
| Data | Azure Table `StorageVolumeSpaceParams` / `NewStorageVolumeSpaceParams` | — | Volume coefficients |

---

## 8. Rewrite Considerations — Calculation-Specific

| Issue | Where | Impact |
|---|---|---|
| Formulas are **plain strings** in Table Storage — no versioning, no tests, no review | `CalculationFormulas`, `CalculatedFieldData` | A typo in the UI silently breaks every StRtS run. |
| The STRTS branch **does not** call `extractParams()` | CalculationController.cs:1186 | StRtS formulas cannot use `[#Param#…]`, `[#Split#…]`, `[#SVSP#…]` tokens — but the admin UI still lets you type them. Latent trap. |
| Interim evaluation order is **table-scan order, not `SeqNumber`** | line 1188 | Cross-references between interim fields rely on luck. |
| Static fields on the controller (`public static IList<...> _listMasterCalculatedFields`) | lines 39-68 | **Thread-unsafe** — concurrent requests can corrupt each other's state. |
| Legacy `Microsoft.WindowsAzure.Storage` SDK | all entities | Deprecated; migrate to `Azure.Data.Tables`. |
| Every Calculate call re-reads **all six tables** end-to-end | lines 950-956 | No caching. ~1-3 s just loading data. |
| Every exception inside NCalc becomes `"N/A"` silently | `EvaluateExpression` | Users see missing numbers with no server log of *which* formula failed. |
| `IsStRtS` is a boolean column on a shared table | CalculatedFieldData | Adding a new tool means adding another boolean column. Consider a `Tool` enum / many-to-many. |
| The API returns raw exception messages on uncaught errors | catch blocks | Information disclosure. |

---

## See Also

- [01-file-inventory.md](01-file-inventory.md) — every file StRtS touches
- [02-api-contracts.md](02-api-contracts.md) — request/response payloads for all StRtS endpoints
- [03-data-contracts.md](03-data-contracts.md) — what StRtS reads and writes
- [diagrams/strts-current-architecture.png](diagrams/strts-current-architecture.png) — whole-system diagram
