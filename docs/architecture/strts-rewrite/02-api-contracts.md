# StRtS — API Contracts

All endpoints are served by the **Request Management API** (ASP.NET Core). Base URL is `{requestmanagement_api_url}` from `environments/environment.ts`. All calls require a bearer JWT from Azure AD/MSAL.

---

## 1. Calculation (shared — critical)

**`POST /api/calculation/result`**

StRtS-specific branch inside [CalculationController.cs](../../../RequestManagement/API/RequestApi/Controllers/CalculationController.cs) (lines 1186-1213).
Called by the frontend every time the user clicks **Calculate**.

### Request
```jsonc
{
  "formulaType": "STRTS",
  "country": "SE",
  "city": "Älmhult",
  "businessUnitCode": "080",
  "cmpFormat": "Meeting Place",
  "dataValidForFY": "FY25",
  "model": [
    { "type": "strtsdecimal", "name": "rangeSR_Ar0001", "value": "12" },
    { "type": "strtsdecimal", "name": "rangeMH_Ar0003", "value": "45" },
    { "type": "strtsdecimal", "name": "spaceSR_Ar0001", "value": "8.5" },
    // ... ~150 entries
    { "type": "split",        "name": "SplitShareSR",   "value": "0.7" },
    { "type": "svsp",         "name": "VolParam_Ar01",  "value": "2.3" }
  ]
}
```

**`type` values seen in practice:** `strtsdecimal` (user input), `split` (SplitShareData lookup), `svsp` (StorageVolumeSpaceParams), `param` (ParameterAreaData), `calc` (intermediate result).

### Response
```jsonc
[
  { "labelName": "SRSpaceNeed",  "value": "312.5", "unit": "sqm", "outputType": "STRTS" },
  { "labelName": "MHSpaceNeed",  "value": "890.2", "unit": "sqm", "outputType": "STRTS" },
  { "labelName": "SSSpaceNeed",  "value": "54.0",  "unit": "sqm", "outputType": "STRTS" },
  // ... one entry per CalculatedFieldData row where IsStRtS=true
  //     + one entry per CalculationFormulas row where OutputType="STRTS"
]
```

### Backend behaviour
1. Switch on `formulaType == "STRTS"`.
2. Load all `CalculatedFieldData` rows where `IsStRtS == true` → these are *interim* calculations.
3. For each, run `NCalc.Expression(formula).Evaluate()` with the `model` as variables. Append the result back into `model` so subsequent formulas can reference it.
4. Load `CalculationFormulas` rows where `OutputType == "STRTS"` → these are *output* fields. Evaluate the same way.
5. Return the combined list.

---

## 2. Save Simulation

**`POST /api/strtssimulation/savestrtssimulation`**

Source: [StRtsSimulationController.cs:39](../../../RequestManagement/API/RequestApi/Controllers/StRtsSimulationController.cs)

### Request
Body: `StRtsSimulation` DTO.
```jsonc
{
  "rowKey": "",                         // empty → new; guid → update
  "country": "SE",
  "city": "Älmhult",
  "businessUnitCode": "080",
  "cmpFormat": "Meeting Place",
  "dataValidForFY": "FY25",
  "inputData":  "{\"rangeSR_Ar0001\":\"12\",\"rangeMH_Ar0003\":\"45\", ... }",
  "outputData": "{\"SRSpaceNeed\":\"312.5\",\"MHSpaceNeed\":\"890.2\", ... }",
  "isSaved": true
}
```
> `inputData` and `outputData` are **serialised JSON strings** (not nested objects) because they are stored that way in Table Storage.

### Response
```jsonc
{ "statusCode": 200, "message": "Saved successfully", "rowKey": "<guid>" }
```

### Backend behaviour
- Looks up existing row by `BusinessUnitCode` (scan of `PartitionKey=STRTS`).
- If found → update RowKey; otherwise → insert new with `RowKey = Guid.NewGuid()`.

---

## 3. List Saved BU Codes

**`GET /api/strtssimulation/listofsavedBucodes`**

Source: [StRtsSimulationController.cs:529](../../../RequestManagement/API/RequestApi/Controllers/StRtsSimulationController.cs)

### Response
```jsonc
[ "080", "123", "200", ... ]
```
Distinct `BusinessUnitCode` values across all `StRtsSimulation` rows. Used by the "Load saved simulation" dropdown.

---

## 4. Generate Excel

**`POST /api/strtssimulation/generateexceldata`**

Source: [StRtsSimulationController.cs:77](../../../RequestManagement/API/RequestApi/Controllers/StRtsSimulationController.cs)

### Request
Same shape as `savestrtssimulation` (the full `StRtsSimulation` DTO with `inputData` and `outputData`).

### Response
`Content-Type: application/vnd.openxmlformats-officedocument.spreadsheetml.sheet` — binary `.xlsx` stream.

### Backend behaviour
1. If `isSaved == true`, call the save logic first (side effect).
2. Open `BlobClient` → container `user-files` → blob `StRtS_Simulation.xlsx`.
3. Download to a `MemoryStream`, open with `ClosedXML.XLWorkbook`.
4. Populate the **`StRtS Input`** worksheet cell-by-cell from `inputData` (e.g. `C4 = Country`, `H4 = City`, `C6 = BUCode`, `C14..H14` = SR range areas, `C16..H16` = MH range areas, `C21..H112` = detail grids).
5. Populate the **`StRtS Output`** worksheet cell-by-cell from `outputData` (e.g. `B3 = SRSpaceNeed`, `B5 = MHSpaceNeed`, ... across the ~80-row output grid).
6. Save workbook back to stream, return `File(stream, "application/vnd...", "StRtS_Simulation.xlsx")`.

---

## 5. Helper — Strip Commas

**`GET /api/strtssimulation/{fieldvalue}`**

Source: [StRtsSimulationController.cs:557](../../../RequestManagement/API/RequestApi/Controllers/StRtsSimulationController.cs)

Internal helper (`removeCommaAndconvert`) that strips thousands separators before Excel cell assignment. **Not called by the SPA**; used inside `generateexceldata`. Safe to delete in a rewrite.

---

## 6. Supporting (shared) endpoints used by StRtS frontend

| Endpoint | Purpose |
|---|---|
| `GET /api/requestorcountrymapping/countries/{userId}` | Country dropdown |
| `GET /api/requestorcountrymapping/cities/{country}` | City dropdown |
| `GET /api/requestorcountrymapping/getBuCodes/{country}/{city}` | BU code dropdown (filters by region) |
| `POST /api/requestorcountrymapping/addnewcity` | Add a city that wasn't in the master list |

These are owned by the shared **Requestor Country Mapping** feature and are reused by almost every request-creation screen in CMPDT.

---

## Error Handling (today)

- Controller actions are wrapped in `try / catch (Exception ex) { _logger.LogError(ex, ...); return StatusCode(500, ex.Message); }`.
- Exception messages are returned verbatim to the client — **this is a rewrite concern** (information disclosure). A rewrite should return a correlation id and log the full exception server-side only.

---

## Auth

Every endpoint above is protected by `[Authorize]` and the `[RoleAuthorize]` filter. The SPA attaches `Authorization: Bearer <msal-jwt>` via the shared `httpService` interceptor.
