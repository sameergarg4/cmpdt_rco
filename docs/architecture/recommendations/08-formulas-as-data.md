# 08 — Formula rules stored as plain strings in Table Storage

**Priority:** 🟠 **P1 — architectural**

---

## What's wrong

The entire calculation behaviour of CMPDT is driven by free-text `Formula` columns in two Azure Table Storage tables:

- `CalculatedFieldData` (PK=`CFIELD`) — ~150 interim formulas
- `CalculationFormulas` (PK=`FUNOP`) — ~80 output formulas

A formula is a raw string like:

```
[TotalShowroomSalesAreaRangeStandard] * [#Param#RangeDefault#Showroom] / [#Split#1101#WGH]
```

It is edited through the Master Data Administration UI, saved with `AddorUpdateItemAsync`, and evaluated at runtime by `NCalc.Expression`.

## Why it matters

| Concern | Impact |
|---|---|
| **No versioning** | An admin edit takes effect instantly and globally. No history, no diff, no "who changed this" trail. |
| **No review** | A typo bypasses all the review gates that apply to code (PR, CI, QA). |
| **No tests** | You cannot unit-test formulas that live in a production database. Every change is tested in prod. |
| **No static analysis** | `[SomeFieldThatDoesntExist]` is only discovered when a real user hits the page. |
| **No types** | `[#Split#1101#WGH]` vs `[#Split#1101#GH]` — one character difference, completely different value. The admin form does not autocomplete. |
| **No referential integrity** | If the admin deletes a Parameter row, every formula referencing it silently returns `"N/A"`. |
| **No rollback** | There is no "revert to last Friday's ruleset". |
| **Data and logic mixed** | It is impossible to tell, from the codebase alone, what the system actually computes. |

## What to do

### Short term (within the current architecture)

1. **Add `Version` and `IsPublished`** columns to both tables. Admin saves → new row with `Version = max+1, IsPublished = false`. A separate "Publish" action flips `IsPublished = true` and deactivates the previous version.
2. **Add an `OnSave` validator** that calls NCalc's parser (without evaluation) on every formula. Reject saves that don't parse.
3. **Add an "impact" screen** that lists every formula referencing a given parameter / interim field. Warn admins before deleting or renaming.
4. **Export the full rule set as JSON** nightly to a versioned Blob (`rulesets/2026-04-24.json`). This gives you audit and rollback.

### Medium term

1. **Move formula text to a Git-tracked file** (`formulas/strts.rules.yaml`). The API loads them from Blob (sourced from the repo on release). Admin UI becomes read-only.
2. **Write unit tests** over the rule set using frozen input fixtures and expected outputs.
3. **Type the parameters**. Instead of `[TurnoverThroughStore]` being a free string, generate a strongly-typed C# class from the rule file so the compiler catches missing parameters.

### Long term

Replace the NCalc string-expression engine with **pure C# calculation code**:
- Faster (no parsing per request).
- Fully testable.
- Type-checked by the compiler.
- Versioned by Git.
- The "admin UI" becomes for *coefficients* (numbers) only, not *formulas* (logic).

Most of the ~80 output formulas in the STRTS path are arithmetic shaped the same way — they can likely be expressed as a few dozen C# methods over a typed domain model.

## Verification

- After step 1: audit trail shows who changed which formula when.
- After step 2: an intentionally malformed save returns a 400 with the parse error, not a silent save.
- After medium-term: new formulas require a PR to merge; CI runs snapshot tests over the fixture outputs.
