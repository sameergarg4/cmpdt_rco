# 10 — Duplicate DI registrations in Program.cs and Startup.cs

**Priority:** 🟡 **P2 — maintainability / footguns**

---

## What's wrong

The project has **both** [Program.cs](../../../RequestManagement/API/RequestApi/Program.cs) and [Startup.cs](../../../RequestManagement/API/RequestApi/Startup.cs) registering services with the DI container. Many of the same registrations appear in both files:

| Registration | Program.cs | Startup.cs |
|---|---|---|
| `CosmosClient` singleton | ~L47 | L47 |
| `Func<string, IMasterDataService>` | ~L70 | L50 |
| `Func<string, IStRtsSimulation>` | L203 | L189 |
| `CacheService` (for `"Calculations"`) | L302 | L237 |
| `CommentService` (for `"Requests"`) | L311 | L246 |
| `DbContext<CosmosCmpContext>` | L48 | L197 |
| … (dozens more) | | |

This is the pattern .NET Core 3.x used (`Startup` class); .NET 6+ moved everything into `Program.cs` with the minimal hosting model. The migration was clearly done **without removing the old `Startup.cs`**, and the codebase has drifted — the two files are no longer byte-for-byte identical.

## Why it matters

- The actual runtime behaviour depends on whichever one `Program.cs` is calling (likely `UseStartup<Startup>()` or the minimal pipeline, not both — but you need to check `Program.cs` to know which).
- Any developer who adds a new registration will guess which file to update and likely update only one. Half the registrations will be missed.
- Because the two files drift, some dependencies work in one environment and silently fail in another (e.g. integration tests that use a different composition root).
- Readers cannot tell what the effective DI graph is without diffing 300 lines.

## What to do

1. **Pick one file.** On modern .NET, prefer `Program.cs` with the minimal hosting model.
2. Diff the two files. For each registration present in only one:
   - Decide which version is correct.
   - Move it into the winning file.
3. Delete the other file.
4. Run the app locally and the test suite after deletion.
5. Add a CI check (or a comment at the top of `Program.cs`) that prevents anyone from re-introducing a `Startup.cs`.

## Side effects

- You may discover some controllers fail to construct because their dependency was only registered in the *other* file. Those need to be added to the winning file.
- Any startup ordering differences (e.g. `UseAuthorization` before vs. after `UseRouting`) will need a single source of truth.

## Verification

- `grep -l "class Startup" RequestManagement/**/*.cs` returns zero matches.
- App boots, Swagger loads, every controller responds to a known-good request.
- Integration tests pass.
