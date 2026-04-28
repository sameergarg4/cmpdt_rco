# 19 — Every calculate re-reads 6 Table Storage tables

**Priority:** 🟡 **P2 — performance / cost**

---

## What's wrong

`GetCalculations` in [CalculationController.cs:950-956](../../../RequestManagement/API/RequestApi/Controllers/CalculationController.cs#L950) reloads all master data on **every** request:

```csharp
_listSplitShare             = await _splitShareDataService.GetActiveList(_pkSplitShare);
_listParamArea              = await _parameterAreaService.GetActiveData(_pkParameterArea);
var rooms                   = await _masterDataService.GetListAsyncByPk(_pkRooms);
_listStorageParams          = await _storageVolumeSpaceService.GetList();
_listNewStorageParams       = await _newStorageVolumeSpaceService.GetList();
_listMasterCalculatedFields = await _calcualtedFieldService.GetListAsync(_pkCalculatedField);
_activeops                  = await _templateDataService.GetActiveCalculations(_pkFUNOutputs);
```

That's **7 sequential Azure Table Storage queries per calculate** (6 actually used by STRTS). Each is a full-partition scan. Latency is ~100-300 ms each → roughly 1-2 s of I/O before a single formula is evaluated.

Worse, the STRTS branch only actually uses two of these tables (`_listMasterCalculatedFields` and `_activeops`). The others are loaded "just in case" for other branches that never execute on this request.

## Why it matters

- User-visible latency — every Calculate click waits ~1-2 s before any computation.
- Azure Storage cost — ~30k RU equivalent per calculate just in reads.
- Throttling risk under load — concurrent requests all scan the same partitions.
- Hides correctness bugs — a stale read during a race (see [#04](04-static-controller-state.md)) is harder to detect when the read always happens.

## What to do

### Short term — cache per instance with TTL

The master data changes only when an admin edits it (rare). Cache it in memory for a few minutes:

```csharp
services.AddMemoryCache();

public class CachedCalculatedFieldService : ICalculatedFieldService
{
    private readonly ICalculatedFieldService _inner;
    private readonly IMemoryCache _cache;

    public Task<IList<CalculatedFieldDataEntity>> GetListAsync(string pk) =>
        _cache.GetOrCreateAsync($"cfield:{pk}", entry => {
            entry.AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5);
            return _inner.GetListAsync(pk);
        });
}
```

5-minute TTL means a formula edit takes up to 5 min to propagate — usually acceptable. Offer an admin action `POST /admin/calc/flush-cache` that evicts the keys on explicit request.

### Better — load per-branch only

The STRTS branch does not need `rooms`, `_listStorageParams`, `_listNewStorageParams`, `_listSplitShare`, or `_listParamArea` directly (they're only touched by `extractParams` in *other* branches). Move the loads into the branches that need them.

### Best — Redis-backed cache shared across instances

A shared Redis cache with explicit invalidation on admin save gets you:
- No per-instance cold start.
- Immediate propagation of admin edits (publish to an invalidation topic).
- Independent scaling.

## Verification

- Baseline: measure p50/p95 of `POST /api/calculation/result` under 10 concurrent users. Record the numbers.
- Apply the memory cache.
- Same load test: p50 should drop by ~80%; p95 similar.
- Admin save → new value visible in a test call within 5 minutes (or immediately after `flush-cache`).
