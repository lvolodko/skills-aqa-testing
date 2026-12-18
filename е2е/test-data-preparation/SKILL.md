---
name: test-data-preparation
description: >-
  Plans and builds test data for API/e2e suites on a shared STG: inventory of
  preconditions per test block, choosing the data source (live call / async
  import / DB fixture / read-only environment data), reuse-first of existing
  helpers, DAOs and spreadsheet builders, cleanup rules, roles/claims emulation,
  time and deadline preparation, honest «нет информации». Use when preparing
  test data before automation, deciding between fixtures and live calls, or
  running a data-prep collegium for a large task.
  Trigger words: подготовка данных, тестовые данные, data prep, фикстура,
  fixture, сид, seed, предусловия, cleanup, блок → способ подготовки.
---

# Test data preparation (per test block)

## Overview

Before writing automation for a set of test cases, decide **how every precondition
is produced**. Do not invent: each decision is grounded in the service code and the
e2e repo; what no source answers is «нет информации» + a question `Q-N`, never a guess.

Works together with `before_create_tests.md` (step 12 of «Сбор информации» lists the
data sources) and with `creating-qaravai-testo-tests` S8 (data) / S9 (cleanup).

## When to use

- A case file (`04-test-cases.md`) is approved or drafted; automation is next.
- Several test blocks (SETs) need different preconditions (promos, SKUs, dictionary
  entries, roles, volume states, history records, export files).
- Deciding whether a state should be reached through the live API/import or via a
  direct DB fixture.
- Large task → data-prep collegium (see «Data-prep collegium» below).

## Workflow

1. **Inventory of preconditions per block.** For each SET list the entities the cases
   need (promo, item, category, dictionary row, role, state, history record, file) and
   check what the e2e repo already produces (helpers, DAOs, steps, spreadsheet builders).
   Output: a table `entity → cases → how the service treats it (file:line) → does the
   e2e repo already cover it`.
2. **Choose the data source per block.** Decision rules:
   - The case itself verifies the creation path (import, handler) → **live call only**;
     a fixture would bypass the very check.
   - The case verifies downstream behavior (approval, API read, export) and the
     upstream path is expensive, blocked by a stub, or the phase is unreachable in
     calendar time (post-deadline windows) → **DB fixture** via existing DAO
     (`CreateOnce` + `Update`), preferably following an existing precedent in the repo.
   - Mixed flows («was created in time → edited after the deadline») → **hybrid**:
     fixture for the starting state, live call for the action under test.
   - Dictionaries / environment data (geo clusters, purchase types, RTC values,
     threshold tables) → **read-only**: read from the API, a template file or SQL;
     never seed, never update — shared STG, RTC-like objects are read-only.
   - Data owned by external services (product catalog, 1P/3P, user roles in a user-api)
     → **cannot be seeded locally**; pick real entities (query helpers) or emulate via
     claims headers where the service supports it; where it does not — «нет информации».
3. **Reuse first.** Before writing any new helper, check: existing `steps/` actions,
   DAOs (`internal/db/*`), spreadsheet builders, cleanup helpers, suite precedents.
   A thin wrapper over a generic existing function beats a new mechanism.
   Duplicates of the same builder in two packages are a defect — one file, one owner.
4. **New code — minimal and in the right place.**
   - Constants (import type, role names) → `internal/constants`.
   - One-operation helpers → `internal/steps` (a step wraps one `allure.Step`).
   - Read/write of one table → DAO in `internal/db/<table>`, next to its siblings;
     do not extend a query struct a live suite already uses — add a sibling method.
   - File builders → `internal/utils/spreadsheet` (typed record with the same tags as
     the service decoder; empty cell = zero value of the typed cell, so «0» vs «empty»
     stays distinguishable); raw cells (non-numeric, fractions) via the existing
     header-values builder.
   - State constructors (S1/S2/S3 …) live in the suite package, named by meaning
     (`stateAwaitingOnly`), not by state code. No universal state engines (YAGNI).
   - Anything pending an open question (`Q-N`) is not built yet.
5. **Roles and access.** When the service reads roles/claims from headers
   (FakeAuth on STG), emulate users by headers, not by accounts: one client
   constructor per transport taking `username` and a ready roles string
   (format per the service parser, e.g. `role;role2:cat1,cat2`), a scope builder
   (`CategoryScopedClientRoles(role, ids...)`), unique synthetic logins
   (`autotest_<suite>_<id>`) so `created_by`-based searches stay isolated.
   Roles read from an external user service by login are **not** emulatable by
   headers — that is a question to QA infrastructure, not a fixture.
6. **Time and deadlines.** If the deadline is computed (not stored), prepare the
   «after deadline» state through the dates of the fixture itself (start `T+N`,
   `0 < N ≤ offset`), never by updating shared dictionaries/threshold tables.
   Read the offset (SQL read-only) to compute expectations. Never build cases on the
   UTC/Moscow day boundary; keep a ±1–2 day margin. RTC flags are read-only: read the
   value, skip the test when the needed branch is off.
7. **Cleanup.** Register on the **outer** `t` only; no `pg.Exec` / `allure.Step`
   inside `t.Cleanup`. `CreateOnce` for fixture rows; logins unique per run; names
   «QA <scenario> <essence>»; dates `T+N` MSK. For rows created by the service itself
   (import results, background jobs) define the delete-by-owner helper with the merge
   that enables the path; if unknown — «нет информации» (leftovers risk on shared STG).
8. **Shared environment constraints.** Respect connection-pool limits (no private
   pools), read-replica lag (wait on the API view, pattern `*Until`), other tenants
   (synthetic logins, no mass updates, minimize fixture lifetime).
9. **Honesty.** Every unknown (dictionary contents on the env, error text, which of
   two enum values the task covers, who cleans service rows) is «нет информации» +
   a `Q-N` per the standard question format. Do not bake a guess into a builder.
10. **Output.** Add to the case file a section «Подготовка данных по блокам»:
    block → method matrix, ordered build plan (items runnable now, without waiting
    for merges), new findings against earlier rounds (numbered, with the action),
    cross-cutting blockers, «нет информации» list. Large task → collegium below.

## Data-prep collegium (large task)

Same panel pattern as the testers panel (`references/testers-panel.md`), one agent
per block group; each writes its own file in `panel/data-prep/`, cases are not
written, code is not changed. Suggested groups: base entities and dictionaries;
file/import builders; roles and access; volume/state/time; API, exports, history,
warehouse import. The lead merges into one file: block → method matrix, common
infrastructure build plan, resolved conflicts between members, new findings vs
previous rounds, blockers, «нет информации». Findings that contradict earlier case
expectations (e.g. a validation skipped on delete rows) are re-verified against the
fresh code and surfaced to the user — never silently accepted.

## Typical mistakes

- Preparing through the live path what a fixture does deterministically (and vice
  versa: fixtures in a case whose subject is the creation path).
- A second copy of an existing builder/DAO; helper options nobody calls (YAGNI).
- Hardcoded dictionary values instead of reading the source the service itself reads.
- Updating shared reference tables or RTC flags instead of shaping own fixtures.
- Cleanup registered on a step `t`, or allure steps inside cleanup.
- Expectations built on the UTC/MSK boundary day, or on unverified RTC flag values.
- Silently baking in an answer to an open question instead of `Q-N`.
