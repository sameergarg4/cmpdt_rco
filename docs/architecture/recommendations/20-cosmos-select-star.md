# 20 — Unbounded Cosmos queries with `SELECT *` patterns

**Priority:** 🟢 **P3 — cost / scalability**

---

## What's wrong

[SDTRequestsController.cs](../../../RequestManagement/API/RequestApi/Controllers/SDTRequestsController.cs) contains several Cosmos queries that:

- Select **dozens of columns** regardless of what the caller needs (the fix-for-[#2](02-cosmos-injection.md) parameterisation should also trim these).
- Have **no `TOP n` / `OFFSET / LIMIT`** — the query returns everything in the partition.
- Iterate `while (iterator.HasMoreResults)` with no max page / no cancellation token — a large partition can stall the request thread for seconds.
- Use `options.MaxConcurrency = 10` but no `MaxItemCount`.

Example — [line 54](../../../RequestManagement/API/RequestApi/Controllers/SDTRequestsController.cs#L54):

```csharp
string queryText =
    "SELECT r.id,r.PartitionKey,r.StoreName,r.RetailerCompany,r.StoreSize, r.StoreFormat, " +
    "r.StoreFormatId, r.LevelofPillarsDim, r.LevelofPillars, r.Dimspecialist, r.ProjectLeader, " +
    "r.ParkingApplication, r.AdditionalParking, r.GlassHouse, r.ClickandCollect, r.ClickandDeliver, " +
    "r.MatrixStoreforPickuppoint, r.ProjectType, r.Address, r.CreatedBy, r.CreatedOn, r.ModifiedBy, " +
    "r.ModifiedOn, r.StatusxStageId, r.StatusName, r.StageName, r.StoreRequestID, r.StoreNumber " +
    "FROM r Where r.PartitionKey = 'REQ'";
```

This returns every SDT request in the container — whatever size that grows to.

## Why it matters

- **Latency** — query time scales linearly with the number of rows in the partition.
- **RU cost** — Cosmos charges per scanned row, not per returned row. Growth in SDT requests means linearly increasing RU bills.
- **Memory** — the API loads everything into a `List<STDRequest>` before returning. Large partitions → large working set per request.
- **UX** — no pagination means the frontend has to render potentially thousands of rows at once.

## What to do

### Short term

1. Add pagination at the API:
   ```csharp
   [HttpGet("sdtrequest")]
   public async Task<ActionResult<PagedResult<STDRequest>>> GetSdtRequest(
       [FromQuery] int pageSize = 50,
       [FromQuery] string? continuationToken = null) { ... }
   ```
2. Use `QueryRequestOptions.MaxItemCount = pageSize` and surface `FeedResponse.ContinuationToken` back to the client.
3. Select only the fields the current screen actually renders.

### Medium term

- Move list queries to a **read-optimised projection** (synced via Cosmos change feed into Azure Cognitive Search or a SQL read model). The list screen queries the projection; the detail screen queries Cosmos by id.
- Add an index on `StoreRequestID` and `PartitionKey` (already default, but verify indexing policy includes the filter fields).

### Add always

- `CancellationToken` on every iterator loop → the request terminates cleanly on client disconnect.
- A `[Produces("application/json")]` attribute so OpenAPI documents what comes back.

## Verification

- Load the SDT list view with 10k mocked rows; baseline p95 latency.
- After paging change: p95 drops to a constant, independent of total rows.
- Cosmos metrics: total RU/second consumed on the list endpoint drops proportionally.
