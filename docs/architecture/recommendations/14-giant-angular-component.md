# 14 — 2,502-line Angular component for Capacity Assessment

**Priority:** 🟡 **P2 — maintainability**

---

## What's wrong

[MainUIApp/MainUIApp/ClientApp/src/app/layout/capacity-assessment/capacity-assessment.component.ts](../../../MainUIApp/MainUIApp/ClientApp/src/app/layout/capacity-assessment/capacity-assessment.component.ts) is **2,502 lines** in a single file.

It holds:

- The entire Capacity Assessment form schema (~150 form controls).
- The payload-building logic for the calculation endpoint (`calculate(1)` — lines 956-1426 alone).
- Response handling that writes back to ~80 output fields (lines 1432-2000+).
- Local display-only math helpers (`calculateRangeShowroom`, `calculateRangeMarkethall`).
- API URL constants for 6+ endpoints.
- Country/city/BU-code dropdown loading.
- Excel download trigger.
- Validation messages, spinners, modal state.

## Why it matters

- Onboarding a new developer to this page requires reading one 2,500-line file.
- A change in any of its concerns risks touching unrelated code.
- No unit tests will ever be written for a component this size.
- IDE navigation, refactoring, and code review all suffer.
- Bundle-size cost — the whole file is loaded up-front.

## What to do

Split by **concern**:

```
capacity-assessment/
├── capacity-assessment.component.ts         ← orchestration only (~200 lines)
├── capacity-assessment.component.html
├── capacity-assessment.component.css
├── capacity-assessment-routing.module.ts
├── capacity-assessment.module.ts
│
├── components/                              ← dumb presentational sub-components
│   ├── project-basic-form/
│   ├── sr-ranges-form/           (showroom ranges)
│   ├── mh-ranges-form/           (markethall ranges)
│   ├── sr-spaces-form/
│   ├── mh-spaces-form/
│   ├── self-serve-form/
│   ├── warehouse-form/
│   └── output-grid/
│
├── services/
│   ├── capacity-assessment.api.ts           ← all HTTP calls (httpService wrapper)
│   ├── capacity-calculation.mapper.ts       ← builds the { formulaType:'STRTS', model:[...] } payload
│   └── capacity-response.mapper.ts          ← unpacks response → typed OutputModel
│
├── state/
│   └── capacity-assessment.store.ts         ← form state + derived values (Angular signals or NgRx)
│
└── models/
    ├── capacity-input.model.ts
    └── capacity-output.model.ts
```

### Rules

- **No `any`** — type every form value, every API response.
- **No business math** in the component. Move totals to a pure function in `services/`.
- **No HTTP calls** in the component. Inject the API service.

### Migration

Do it in thin slices:
1. Extract `output-grid` subcomponent first (it's read-only, lowest risk).
2. Then `project-basic-form` (country/city/BU/FY).
3. Then one range/space block at a time.
4. The 2,502-line component shrinks naturally; once it's below ~500 lines, finish by extracting the API + mapper services.

Each slice ships independently.

## Verification

- After each slice, the page still renders identically and calculate still returns the same numbers.
- Final line count of `capacity-assessment.component.ts` < 300 lines.
- Each sub-component has a `.spec.ts` with at least a render test.
