# 12 — `InputData` / `OutputData` stored as JSON strings in a Table row

**Priority:** 🟡 **P2 — data model**

---

## What's wrong

[Core/Data/StRtsSimulationEntity.cs](../../../RequestManagement/API/RequestApi/Core/Data/StRtsSimulationEntity.cs) stores the full StRtS simulation as two opaque JSON-string columns:

```csharp
public string InputData  { get; set; }  // e.g. "{\"rangeSR_Ar0001\":\"12\",\"rangeMH_Ar0003\":\"45\", …}"
public string OutputData { get; set; }  // e.g. "{\"SRSpaceNeed\":\"312.5\", …}"
```

Each is a serialised JSON object with ~150 / ~80 fields respectively. Azure Table Storage stores them as plain strings — **no schema, no querying, no indexing.**

## Why it matters

- You cannot answer operational questions like "show all simulations where `rangeSR_Ar0001 > 100`" without downloading every row, deserialising it, and filtering in memory.
- When the frontend adds, removes, or renames a field, **old rows silently become stale**. No migration, no version field, no detection.
- Two-way round-trip (read → edit → save) works fine per-field, but partial updates are impossible — you must read the whole blob, modify, write back.
- `OutputData` is persisted, but it was computed from rules in `CalculatedFieldData` that may have changed since. There is no snapshot of *which rule version produced this output*. Historical data cannot be audited.
- BI/reporting tools see only two string columns.

## What to do

### Short term

1. **Add a `SchemaVersion` column** to the entity. Default to `1`. Every time the frontend changes its field set, bump it. The backend can then know how to deserialise old rows.
2. **Add a `RulesetVersion` column** that captures the version of the formula set that produced `OutputData`. See [#08 Formulas-as-data](08-formulas-as-data.md) for how to version the ruleset.

### Medium term

Move the data to a store that can query the fields:
- **Cosmos DB** — each field a property of the document. You get `WHERE c.input.rangeSR_Ar0001 > 100`.
- **Azure SQL** — flatten to columns. More rigid schema, but gets you `INDEX` and `JOIN`.

A rough Cosmos document shape:
```jsonc
{
  "id": "<guid>",
  "type": "strts-simulation",
  "schemaVersion": 2,
  "rulesetVersion": "2026-04-24",
  "country": "SE", "city": "Älmhult", "businessUnitCode": "080",
  "cmpFormat": "Meeting Place", "dataValidForFY": "FY25",
  "input":  { "rangeSR_Ar0001": 12, "rangeMH_Ar0003": 45, … },
  "output": { "SRSpaceNeed": 312.5, "MHSpaceNeed": 890.2, … },
  "createdBy": "user@ikea.com", "createdOn": "…",
  "modifiedBy": "user@ikea.com", "modifiedOn": "…"
}
```

Partition key: `country` or `businessUnitCode` (depending on typical access pattern).

### Migration

Because the entity is narrow (country, city, BU code, CMPFormat, FY, two blobs, timestamps), the migration is a read-all-rows / deserialise / write-to-cosmos job — ~a few hundred rows total today, feasible in a single script.

## Verification

- After migration, the StRtS backend can serve queries like `GET /api/strtssimulation?country=SE&rangeSR>100` in a few ms.
- Deleting a field from the SPA form does not orphan the stored value — the document still has it.
- The ruleset version on an old row tells you which formula set produced the cached output.
