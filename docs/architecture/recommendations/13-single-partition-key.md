# 13 — Single hard-coded partition key `"STRTS"`

**Priority:** 🟢 **P3 — scale ceiling, not a current problem**

---

## What's wrong

[StRtsSimulationController.cs:27](../../../RequestManagement/API/RequestApi/Controllers/StRtsSimulationController.cs#L27):

```csharp
private const string partitionKey = "STRTS";
```

Every row in the `StRtsSimulation` table shares `PartitionKey = "STRTS"`.

## Why it matters

Azure Table Storage throughput is **per partition**. A single partition is capped at **2,000 entities/sec** and **20 MB/sec** of ingress/egress. All of StRtS lives in one partition, which:

- Caps write throughput on save.
- Caps read throughput on `listofsavedBucodes` (which scans the whole partition).
- Means you cannot horizontally scale reads — a region-wide failure hits all StRtS simultaneously.

Today, StRtS has on the order of **hundreds of rows** and a handful of requests per minute → the ceiling is a long way off. So this is **P3**, not P1.

But:
- When you migrate off the legacy SDK ([#11](11-legacy-storage-sdk.md)) or replatform to Cosmos ([#12](12-json-blobs-in-tables.md)), choose a proper partition key *now* — it's effectively free at migration and expensive later.

## What to do

### If you keep Azure Table Storage

Pick a partition key with natural spread:

| Candidate | Pros | Cons |
|---|---|---|
| `Country` (`"SE"`, `"DE"`, …) | ~30 partitions, natural access locality | Uneven — SE/DE large, others tiny |
| `Country#FY` (`"SE#FY25"`) | Time-bounded, smaller partitions | More complex range queries |
| `BusinessUnitCode` | One partition per store | 1 row per partition = overkill, hurts list queries |

Recommended: **`Country`** as partition key, `BusinessUnitCode + FY` as row key.

### If you move to Cosmos

The same guidance applies. Pick partition key at design time — changing it later requires a full data migration.

## Verification

- Pick a partition key before migration.
- Seed data with realistic distribution and run a load test showing per-partition throughput staying below the cap.
