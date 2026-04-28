# 18 — No automated tests on StRtS or the calculation engine

**Priority:** 🟠 **P1 — any change is a prod experiment**

---

## What's wrong

Searching the repository for tests that exercise StRtS or the calculation engine finds **nothing meaningful**:

- `RequestManagement/API/RequestApI.Tests/` exists but does not cover `StRtsSimulationController`, `CalculationController`, or the NCalc wrapper.
- The frontend has `capacity-assessment.component.spec.ts` scaffolding but no behavioural tests.
- No fixture of known-good inputs → expected outputs exists anywhere.

## Why it matters

Every recommendation in this folder — fixing the static state race ([#04](04-static-controller-state.md)), reordering evaluation ([#06](06-interim-formula-order.md)), migrating the storage SDK ([#11](11-legacy-storage-sdk.md)), splitting the controller ([#15](15-mixed-concern-controller.md)), replacing the template ([#16](16-hardcoded-excel-cells.md)) — is **high-risk** because there is no way to tell whether the outputs changed.

The only safety net today is "ask an SME if it looks right", which:
- Doesn't scale.
- Only catches obvious errors, not off-by-one or last-decimal drift.
- Puts the rewrite on hold every time an SME is unavailable.

## What to do

### Step 1 — Characterisation tests (before touching anything)

Pick **5-10 realistic StRtS input payloads** from prod (anonymised). For each:

1. Call the current production `POST /api/calculation/result` and save the response JSON as a fixture under `tests/fixtures/strts/`.
2. Write a test that posts the same payload to the code-under-test and asserts the response equals the fixture (field-by-field, with a tolerance of 1e-6 for decimals).

This is a **characterisation test** — it doesn't prove the code is *right*, only that it hasn't *changed*. That is exactly what you need to refactor safely.

```csharp
[Theory]
[MemberData(nameof(StRtsFixtures))]
public async Task Strts_Produces_Same_Output_As_Baseline(string fixtureName)
{
    var (request, expected) = LoadFixture(fixtureName);
    var actual = await _sut.GetCalculations(request);

    foreach (var exp in expected)
    {
        var act = actual.Value.Single(x => x.LabelName == exp.LabelName);
        Assert.Equal(exp.Value, act.Value, new DecimalToleranceComparer(1e-6m));
    }
}
```

### Step 2 — Unit tests around NCalc / EvaluateExpression

Small tests that feed one formula and one parameter set and assert the result — quick feedback for future formula engine changes.

### Step 3 — Contract tests for the API

Pact-style or simple integration tests hitting `POST savestrtssimulation`, `POST generateexceldata` against an in-memory storage fake. Guards the HTTP contract the frontend depends on.

### Step 4 — Frontend Cypress / Playwright smoke tests

One end-to-end test: log in, fill the Capacity Assessment form with known values, click Calculate, assert the output grid shows the baseline numbers.

## Verification

- Running the test suite on unchanged main passes.
- Running the suite after a known-breaking change (e.g. change `*` to `/` in one formula) fails loudly and points to the exact LabelName that diverged.
