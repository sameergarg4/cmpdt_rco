# 03 — Raw exception messages returned to clients

**Priority:** 🟠 **P1 — information disclosure**

---

## What's wrong

Many controllers simply rethrow exceptions or return the message verbatim.

[SDTRequestsController.cs:77](../../../RequestManagement/API/RequestApi/Controllers/SDTRequestsController.cs#L77):
```csharp
catch (Exception ex)
{
    throw ex;       // preserves original stack, but lets the framework serialise it
}
```

[StRtsSimulationController.cs](../../../RequestManagement/API/RequestApi/Controllers/StRtsSimulationController.cs) (multiple sites):
```csharp
catch (Exception ex)
{
    _logger.LogError(ex, "...");
    return StatusCode(500, ex.Message);   // raw message returned to client
}
```

## Why it matters

- Exception messages often leak implementation details: table names, column names, SQL fragments, stack traces, connection strings (on `SqlException`), Cosmos RU costs, file paths.
- Helps attackers map the schema and pivot attacks.
- Violates OWASP A05:2021 (Security Misconfiguration) and A09:2021 (Logging & Monitoring Failures).

## What to do

Introduce **central exception handling middleware** (the project already has `app.ConfigureExceptionHandler()` in `Startup.cs:267` — use it):

```csharp
public class GlobalExceptionHandler : IMiddleware
{
    private readonly ILogger<GlobalExceptionHandler> _logger;

    public async Task InvokeAsync(HttpContext ctx, RequestDelegate next)
    {
        try { await next(ctx); }
        catch (Exception ex)
        {
            var correlationId = Guid.NewGuid().ToString();
            _logger.LogError(ex,
                "Unhandled exception. CorrelationId={CorrelationId} Path={Path}",
                correlationId, ctx.Request.Path);

            ctx.Response.StatusCode  = StatusCodes.Status500InternalServerError;
            ctx.Response.ContentType = "application/problem+json";
            await ctx.Response.WriteAsJsonAsync(new {
                type   = "https://httpstatuses.io/500",
                title  = "Internal Server Error",
                status = 500,
                correlationId       // clients quote this when reporting issues
            });
        }
    }
}
```

Then remove every per-controller `try/catch(Exception)` that does nothing but rethrow or return `ex.Message`.

## Related

- Return `ProblemDetails` (RFC 7807) for **all** error responses, not just 500s.
- Use the correlation id as the request trace id so logs are searchable end-to-end.
- Never log user-supplied payloads that may contain PII without masking.

## Verification

- Trigger an exception in dev (e.g. invalid Cosmos query) and confirm the client sees only `{ title, status, correlationId }`, no stack.
- Confirm Application Insights has the full exception with the same correlation id.
