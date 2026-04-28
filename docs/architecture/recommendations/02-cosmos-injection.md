# 02 — SQL / NoSQL injection in Cosmos queries

**Priority:** 🔴 **P0 — exploitable injection in production code**

---

## What's wrong

Multiple Cosmos DB queries are built with **string concatenation of user-controlled input**, with **no parameterisation**.

### Examples

[SDTRequestsController.cs:85](../../../RequestManagement/API/RequestApi/Controllers/SDTRequestsController.cs#L85):
```csharp
string queryText =
    "SELECT r.id,..., r.StoreRequestID FROM r " +
    "Where r.PartitionKey = 'REQ' and r.StoreRequestID = '" + requestId + "'";
```

`requestId` comes straight from the URL path (`[HttpGet("sdtrequestbyid/{requestId}")]`).

Same pattern repeats on lines 108, 141, 173, 443 of the same file:
```csharp
"... WHERE r.StoreRequestID= '" + requestId + "' and r.PartitionKey='PREPOP'"
"... WHERE r.StoreRequestID= '" + requestId + "' and r.PartitionKey='MAINOP'"
"... WHERE r.StoreRequestID= '" + commentModel.RequestId + "' and r.PartitionKey='REQ'"
```

[CalculationController.cs](../../../RequestManagement/API/RequestApi/Controllers/CalculationController.cs) cache methods (around lines 410-470) do the same thing with `cmpName`, `cmpType`, `source`, `id`, `allInputs`.

## Why it matters

An attacker can supply `requestId = abc' OR '1'='1` to:
- **Exfiltrate other customers' data** (Cosmos cross-partition read).
- **Break out of the partition key filter** and read the entire container.
- **Inject projections** that leak fields deliberately omitted from the `SELECT`.

Cosmos DB does not execute arbitrary code from injected SQL (no stored procedures unless explicitly called), but **data exfiltration is trivial**.

Because Cosmos containers hold store-request business data, this is a **GDPR / customer-data exposure** risk.

## What to do

Use `QueryDefinition` with parameters for **every** Cosmos query. Example fix for the first case:

```csharp
var queryDef = new QueryDefinition(
    "SELECT r.id, r.PartitionKey, r.StoreName, ... FROM r " +
    "WHERE r.PartitionKey = @pk AND r.StoreRequestID = @rid")
  .WithParameter("@pk",  "REQ")
  .WithParameter("@rid", requestId);

FeedIterator<STDRequest> iterator =
    container.GetItemQueryIterator<STDRequest>(queryDef, requestOptions: options);
```

Apply the same change to every concatenated query in:
- `SDTRequestsController.cs` (5+ sites)
- `CalculationController.cs` (cache methods — 6+ sites)
- `NewStoreRequestsController.cs` (grep for `queryText` / `"' + "`)
- Any other controller that builds Cosmos queries with `+`.

Add a **lint rule** or unit test that scans for the pattern `\"' \+` in `.cs` files under `Controllers/` and fails the build.

## Secondary hardening

- Validate `requestId` shape at the API boundary (regex — e.g. `^[A-Za-z0-9-]{1,50}$`) before it reaches the query layer.
- Return `400 Bad Request` on invalid input instead of propagating it.
- Use `CancellationToken` on iterator reads to prevent tying up the thread pool with slow injected scans.

## Verification

- `grep -rnE "\"\+.*\+\s*\"'" --include="*.cs" RequestManagement/` → zero hits in controllers.
- Add a smoke test that sends `requestId = "x' OR '1'='1"` and asserts a 400 response.
