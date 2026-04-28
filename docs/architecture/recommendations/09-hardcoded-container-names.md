# 09 — Hard-coded Cosmos container names in Startup / Program

**Priority:** 🟡 **P2 — maintainability**

---

## What's wrong

Two Cosmos-backed services in [Startup.cs:237](../../../RequestManagement/API/RequestApi/Startup.cs#L237) and [Startup.cs:246](../../../RequestManagement/API/RequestApi/Startup.cs#L246) have their container names **hard-coded**:

```csharp
CacheService   cosmosDbService = new CacheService(client,   configuration.GetSection("CosmosDb").GetValue<string>("DatabaseName"), "Calculations");
CommentService cosmosDbService = new CommentService(client, configuration.GetSection("CosmosDb").GetValue<string>("DatabaseName"), "Requests");
```

The same duplication exists in [Program.cs:302](../../../RequestManagement/API/RequestApi/Program.cs#L302) and [Program.cs:311](../../../RequestManagement/API/RequestApi/Program.cs#L311).

Meanwhile:
- `appsettings.json > CosmosDb.ContainerName` = `"Requests"` (used by `NewStoreRequestsController`, `CosmosCmpContext`)
- `appsettings.json > SDTCosmosDb.ContainerName` = `"SDTRequests"` (used by `SDTRequestsController`)
- `"Calculations"` is **not configured anywhere** — it only appears as a C# string literal.

## Why it matters

- The name `"Calculations"` cannot be overridden per environment without a recompile.
- It is easy to miss when renaming/relocating a container.
- Inconsistent: some containers come from config, some are hard-coded.
- Grepping the codebase for container usage is harder because some names are strings in `.cs`, some in `.json`.

## What to do

1. Add to `appsettings.json`:
   ```jsonc
   "CosmosDb": {
     "DatabaseName":          "CMPDBPROD",
     "RequestsContainer":     "Requests",
     "CalculationsContainer": "Calculations"
   }
   ```
2. Bind with a typed options class:
   ```csharp
   public class CosmosDbOptions
   {
       public string DatabaseName          { get; set; }
       public string RequestsContainer     { get; set; }
       public string CalculationsContainer { get; set; }
   }
   services.Configure<CosmosDbOptions>(Configuration.GetSection("CosmosDb"));
   ```
3. Inject `IOptions<CosmosDbOptions>` into `CacheService` and `CommentService`.
4. Delete the duplicated `InitializeCosmos…ClientInstance` methods — the same CosmosClient singleton registered at [Startup.cs:47](../../../RequestManagement/API/RequestApi/Startup.cs#L47) can be reused.

## Related

- See [#10 Duplicate DI registrations](10-duplicate-di-registration.md) — the same services are registered in both `Startup.cs` and `Program.cs`.

## Verification

- `grep -n '"Calculations"\|"Requests"' **/*.cs` returns zero matches in any non-test file.
- Swapping `CalculationsContainer` in appsettings points the cache at a different container without code changes.
