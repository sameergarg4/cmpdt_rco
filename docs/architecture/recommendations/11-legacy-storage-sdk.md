# 11 — Legacy `Microsoft.WindowsAzure.Storage` SDK

**Priority:** 🟡 **P2 — deprecated dependency**

---

## What's wrong

All Azure Blob and Table Storage code uses the **legacy** `Microsoft.WindowsAzure.Storage` NuGet package:

```csharp
using Microsoft.WindowsAzure.Storage;
using Microsoft.WindowsAzure.Storage.Blob;
using Microsoft.WindowsAzure.Storage.Table;
```

Seen in [StRtsSimulationController.cs](../../../RequestManagement/API/RequestApi/Controllers/StRtsSimulationController.cs), [SDTRequestsController.cs](../../../RequestManagement/API/RequestApi/Controllers/SDTRequestsController.cs), [CalculationController.cs](../../../RequestManagement/API/RequestApi/Controllers/CalculationController.cs), every `*Entity.cs` under [Core/Data/](../../../RequestManagement/API/RequestApi/Core/Data/), and [CloudTableManager](../../../RequestManagement/API/RequestApi/Core/Data/CloudTableManager.cs).

Microsoft **deprecated** this package in 2020. The replacements are:
- Blob: `Azure.Storage.Blobs`
- Table: `Azure.Data.Tables`

Both are part of the modern unified `Azure.*` family and use `DefaultAzureCredential` for Managed Identity auth.

## Why it matters

- No security patches — if a vulnerability is found in the legacy SDK, it will not be fixed.
- The modern SDK supports **Managed Identity / Azure AD auth**, removing the need to ever store a connection string with an account key ⇒ directly helps mitigate [#01 Secrets in appsettings](01-secrets-in-appsettings.md).
- Better performance, async throughout, better telemetry, pipeline policies.
- Dropped support in newer .NET versions is not guaranteed.

## What to do

Do this as part of the StRtS rewrite, not as a standalone change (it touches every storage call).

### Migration plan

1. **Add** `Azure.Storage.Blobs` and `Azure.Data.Tables` NuGet packages alongside the legacy one — they can coexist.
2. **Introduce a new `IStorageGateway`** abstraction that wraps the new SDKs. Do not change the existing classes.
3. **Migrate one service at a time**, starting with `StRtsSimulationService` (small, isolated).
4. Once a service is migrated, **remove its legacy using statements**.
5. When no `.cs` file still imports `Microsoft.WindowsAzure.Storage`, remove the package reference.

### Entity mapping

Legacy `TableEntity` classes cannot be reused directly. `Azure.Data.Tables` uses `ITableEntity` or plain POCOs with attributes. Minimal change per entity:

```csharp
// before
public class StRtsSimulationEntity : TableEntity { ... }

// after
public class StRtsSimulationEntity : ITableEntity
{
    public string PartitionKey { get; set; }
    public string RowKey       { get; set; }
    public DateTimeOffset? Timestamp { get; set; }
    public ETag ETag { get; set; }
    // ... the rest unchanged
}
```

### Auth

Also migrate from connection string to managed identity:
```csharp
var blobClient = new BlobServiceClient(
    new Uri("https://weucmpazstorage.blob.core.windows.net"),
    new DefaultAzureCredential());
```

This lets the app service's MI be granted `Storage Blob Data Contributor` in Azure RBAC, and the account key disappears entirely.

## Verification

- `grep -rn "Microsoft.WindowsAzure.Storage" RequestManagement/ --include="*.cs"` returns zero hits.
- `grep -rn "AccountKey=" RequestManagement/ --include="*.json"` returns zero hits.
- All integration tests still pass.
