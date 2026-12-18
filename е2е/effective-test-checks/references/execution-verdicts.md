# Execution discipline: verdicts, evidence, and reporting

Rules for *running* checks (manual or exploratory) — how to arrive at a
verdict and what to do with findings. For designing the checks themselves,
see the SKILL.md; for reporting a detected problem, see `defect-reports`.

## Verdicts

| Verdict | When to use |
|---------|-------------|
| **Pass** | Observed artifact matches the expected result |
| **Fail** | Observed artifact deviates from the expected result |
| **Not tested** | The check was not executed |
| **Blocked** | Environment / dependency prevented execution |

### Verdict ↔ session report «Итог» (one mapping for all skills)

`test-session-report` uses these Russian labels in its «Итог» column; the icons are defined there (one set for chat, one for JIT).

| Verdict | «Итог» in `test-session-report` | Note |
|---------|--------------------------------|------|
| **Pass** | Успешно | — |
| Pass with a caveat | Замечание | Expected result met, but with a caveat: coverage gap, behaviour outside the task |
| **Fail** | Ошибка | Fail ≠ product defect by default: the cause can be a product defect, a test defect or the environment; classify before filing a bug (`defect-reports`) |
| **Blocked** | Заблокировано | With what blocked it |
| **Not tested** | Не проверено | With the reason |

- A Pass/Fail verdict is based **only on an observed artifact**: screenshot,
  request/response body, log, DB dump. «It should work by the logic» is not
  a verdict.
- If you did not verify — write **Not tested** and why. If the environment
  got in the way — **Blocked** with the reason. Blocked is not Fail: they
  have different owners and different next actions.
- Never silently upgrade Blocked to Fail or drop the check from the report —
  that hides coverage gaps.

## Logging deviations

- Log every deviation from requirements/mockup **immediately**, even a minor
  one. No «it's small, I'll clarify later» — later never comes, and the
  artifact (screenshot, payload, log) is gone by then.
- A deviation you decided not to log is a decision you must be able to
  defend in the run report; the default is to log.

## Forms and submissions

- A form check does not end at «the submit button became active». Inspect
  the **actual submit payload**:
  - `[object Object]` and other stringification artifacts,
  - empty or wrongly serialized fields,
  - rubles sent instead of kopecks (currency/unit mismatches).
- The UI may look correct while the payload is broken — the payload, not the
  screen, is what the backend receives.

## Run report hygiene

- Each verdict carries its evidence link (screenshot, request/response,
  log line, query result).
- Every Not tested / Blocked item stays visible in the report with its
  reason — the report shows what was *covered*, not only what *passed*.
