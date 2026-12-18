---
name: rnd-test-scenarios
description: >-
  Turns a large RnD/ТЗ Confluence page (feature-level design with variant
  tables: input-file validation, per-SKU mock responses, ClickHouse fixtures,
  report/Excel checks) into an RnD test-scenario document: SET-grouped case
  sets with stable forever IDs, open questions Q-N (addressee, priority,
  answer variants), risks, priorities, parameterized variant matrices for e2e
  (combined-file row variants; one artifact — per-key variants with negative
  control), verification levels, QA-handles backlog, traceability mapping to
  e2e sub-suites and TableTest. Use when asked to prepare test scenarios from
  an RnD page / big BT, including parameterized ones for e2e tests. For
  ordinary per-handle tasks use before_create_tests.md instead.
  Trigger words: RnD, ТЗ, БТ, RnD-сценарии, сценарии для автотестов,
  параметризированные сценарии, матрица вариантов, тестовые сценарии из БТ,
  e2e сценарии, test scenarios.
---

# RnD test scenarios from a big BT (feature-level RnD page)

## Overview

An RnD page usually already contains the variants: nested tables «Входные
данные / варианты», «Вариант → Ответ зависимости → Ожидаемый результат», steps
and expected results. The job is **not to invent new coverage** — it is to:

1. reconstruct the BT's messy nested tables into clean per-area case sets;
2. make every expectation sourced (BT quote, contract field, code) — unknowns
   become `Q-N` questions, never guesses;
3. design **parameterized runs** (few executions covering many variants) with
   explicit invariants;
4. map sets to e2e sub-suites and record what test infrastructure is missing.

The unified flow rules of `creating-qaravai-testo-tests/before_create_tests.md`
apply and win: «Ничего не придумывать», the `Q-N` standard (hypothesis + answer
variants + consequence for cases), the stop-crane rule, ID discipline, P0–P3
case priority scale, approval stop after the case list.

## When to use / not

| Situation | Skill |
|---|---|
| Input is a feature-level RnD page / big ТЗ (validation + integrations + report artifact + UI), variants given as tables | this skill |
| Input is an ordinary task: one handle / narrow change | `before_create_tests.md` («Единый поток») |

## Before designing: three scoping questions

Answer these **before any set is designed** — they decide what the document
contains at all. Answers come from the BT, the story and the code; an answer
without a source is marked «требует уточнения» + `Q-N`.

| # | Question | What it produces | Where it lands |
|---|---|---|---|
| 1 | **Что мы тестируем?** Which part of the feature is in scope: the upload/validation flow, the report artifact, enrichment integrations, calculations, UI? What is explicitly out of scope? | Scope statement of the document | Header (scope line) |
| 2 | **Что из флоу мы можем автоматизировать?** Which steps are reachable in e2e at all: is the UI ready or only API, which dependencies are mockable per key, which reference data is readable, what stays manual (and why) | The automation boundary: what goes to e2e, what stays manual and which QA-handles are missing | Sections «QA-handles needed», «Manual testing task» |
| 3 | **На какие логические блоки можно разбить для тестирования?** Independent verifiable areas: input-file validation, each external integration → its cells, calculations, output artifact, UI | The SET list with prefixes — the skeleton of section 4 | Case sets |

**How to split into blocks (hybrid: blocks by verification area, delivery by
task).** Blocks are cut by **what is observed**, not by who implemented it —
a dev task is the delivery vehicle of a block, not its boundary:

- an observable artifact (input file, output Excel/report, UI) → a block; one
  artifact's validation rules = one block;
- an external dependency (its contract → cells of the artifact) → a block, or
  a variant matrix inside the artifact's block when it is an e2e-with-mocks run;
- a calculation / data source (own ClickHouse, formulas) → a block;
- UI is always one final block, run when the frontend is ready;
- a cross-block user flow is not a block of its own — it lives as
  Given-When-Then cases inside the blocks it passes through.

Then map blocks to tasks: one block = one (rarely two) task
`[<Service>][QA] Автотесты: <область>` — tests of the block merge with the
task's code, while the SET names stay stable when the task split changes.

Record the three answers in the header (scope, automation boundary) and the
block list as the SET skeleton — the scoping is visible at approval, not
reconstructed from the case tables.

## Scenario document template — required sections

Every section below is required; an empty section is written with an explicit
«none» rather than omitted.

```markdown
# [RnD][QA] Test Scenarios: <feature name>

## 1. Header
Sources (page id/title, linked story) · date of actuality · owner · legend
(cell marks, Q-N, T = run day, priority scale)

## 2. Open questions
| # | Question | Addressee | Priority | Answer |   # Q-01, Q-02 …

## 3. Risks
| Risk | Impact | Mitigation (case / question) |

## 4. Case sets
### SET <PREFIX> — <verification area>
| ID | Case | Data / steps | Expected result | Priority |

## 5. Given-When-Then for critical cases

## 6. QA-handles needed (test-infrastructure backlog)

## 7. Manual testing task (cases that stay manual and why)

## 8. Traceability and e2e suite mapping
Traceability chain: case ID → Jira task → sub-suite/test.

## 9. Maintenance rule (when the document is re-checked)
```

**ID rules.** Group sets by verification area, one prefix per set (`CR` —
input-file validation, `IN` — external integrations → cells, `CALC` —
calculations, `XL` — output-file values, `XL-F` — fixed formulas, `UI` —
interface). Case IDs are **stable forever**: they are referenced by open
questions, Jira tasks, Allure titles and Bugston — never renumber, never
repurpose; a removed case is marked «снято». Numbers are not reused. Set names
become sub-suite names later — keep them stable.

## Working with the BT tables

- Confluence nested tables export as mangled markdown. **Reconstruct every
  variant row into a clean table before using it** — never quote the mess and
  never design from the mangled text (a misread row = a wrong expectation).
- Keep expected values in the BT's own wording; error texts and cell marks
  (`#ТЕХНИЧЕСКАЯ ОШИБКА`, `#НЕКОРРЕКТНАЯ_ВАЛЮТА`) verbatim, in quotes.
- A BT marker «уточнить …» becomes a `Q-N` row; the case keeps the marker
  «уточнить (Q-N)».
- A BT contradiction (requirement vs requirement, BT vs contract) is not fixed
  silently — it becomes a question / conflict per `before_create_tests.md`.
- Cases beyond the BT (your own ideas) go to the «beyond BT / Упущено» list as
  **candidates without an invented expectation** — they get an expectation only
  after the analyst answers, i.e. via a `Q-N`.

## Parameterized scenario patterns

The BT wording fixes the form — keep the form the BT prescribes
(«один файл со всеми вариантами» vs «отдельный SKU для каждого варианта»).

**Form 1 — combined-file row variants (input validation).** One file, one row
per invalid/valid value, one upload, one terminal status. The aggregation is
the behavior under test, so assertions are:
- task status and that the file was processed **to the end** (no fail-fast);
- exactly **one** aggregated error listing all invalid rows with exact column
  name and row numbers;
- a fully valid row is **not mentioned anywhere** in the error;
- cannot proceed past validation.

**Form 2 — one artifact, per-key variants (integration/enrichment).** One
input file, a separate key (SKU) per variant, the dependency response
configured **per key** (mock `withValue(sku, response)`). Assertions:
- each row filled from its own configured response — values never mixed
  between variants;
- rows located **by key, not by order**; the response element order is
  deliberately different from the file row order;
- the Go test table is the single source of truth for both the mock setup and
  the assertions.

**Invariants of every parameterized set (negative control):**
- an error of one variant does not break the report or other variants;
- absence of data is not a technical error → empty cell, report still generated;
- `0` is a value, not absence of data;
- boundary variants: minimal unit (one kopeck / one decimal), exactly min/max,
  precision beyond display (>2 decimals — «не округляем»);
- fixtures that must be **excluded** (wrong BU, other quarter, excluded cost
  components, extra SKUs) are filled with **non-zero** values so wrong
  inclusion visibly changes the result.

**Worked example (Form 2, set `IN-BSP` — column O from BSP Gateway
`GetItemPricesV1.federal_price`):**

| ID | Variant | Response `federal_price` | Expected in O | Priority |
|---|---|---|---|---|
| IN-14 | RUB int | `units=12345, nanos=0, RUB` | number `12345` | High |
| IN-15 | RUB with kopecks | `units=12345, nanos=670000000, RUB` | number `12345,67` | High |
| IN-16 | one kopeck | `units=100, nanos=10000000, RUB` | `100,01` | Medium |
| IN-17 | >2 decimals in nanos | `units=100, nanos=678000000, RUB` | not rounded | Medium |
| IN-18 | zero price | `units=0, nanos=0, RUB` | `0`, no error | Medium |
| IN-19 | wrong / empty currency | `currency_code = KZT` / `""` | `#НЕКОРРЕКТНАЯ_ВАЛЮТА` | High |
| IN-20 | field absent | item returned, `federal_price=nil` | empty cell; report OK | Medium |
| IN-21 | SKU absent from response | no entry in `items` | empty cell; report OK | Medium |

Steps (shared): one input file with one SKU per variant → per-SKU mock answers
from this table, item order shuffled → remaining mandatory mocks → run →
terminal status → open output Excel → check value, numeric cell type, format.
Overall invariants: report generated and downloadable; matching by SKU
independent of element order; one bad SKU does not block others.

## Verification levels

Classify every set; the BT states the level per case — keep it, a missing
level is a `Q-N`:

| Level | What it means | Typical checks |
|---|---|---|
| E2E with mocked externals | real upload/report flow, dependencies mocked per key | task status, cell values, aggregated errors |
| Integration with own ClickHouse | the test raises its own CH, creates tables from SQL fixtures, **writes per-variant data itself and cleans it before the next variant** | source-selection logic, aggregation over SUMs (never an average of per-row percentages) |
| Real builder check | report built by the real Excel builder, XLSX opened via `excelize` | `GetCellFormula` verbatim vs BT; relative refs shift row, absolute refs do not; summation ranges end at `1048576`; no fixed values instead of formulas |

## Dates, environment and shared-stand rules

- Dates relative to the run day (`T`, `T±N`, MSK); quarters («previous
  completed quarter») computed relative to the run date, never hardcoded.
- Dictionary/environment values (budget limits, thresholds) are **read at
  run time** and the expectation is computed from them — shared STG is
  read-only for reference data.
- Data sources per block, fixtures and cleanup — `test-data-preparation`.

## Mapping to e2e automation

- Traceability chain: **case ID → Jira task → sub-suite/test** (Allure title
  contains the case ID). Fill the «Автотест» column as code lands.
- A matrix of same-type cases → one TableTest (form per `api-test-architecture`
  S7: static literal cases vs `BeforeAll`-built when runtime data is needed);
  single end-to-end flows → separate `Test*`.
- One verification area → one sub-suite; a Jira task covers an **area**, not a
  case. Proposed decomposition is text-only — no tasks are created without the
  user's approval.
- Infrastructure that automation needs (per-key mocks, test ClickHouse with
  SQL fixtures, QA-handles to read reference data, API instead of UI submit)
  goes to section «QA-handles needed» — these are blockers for automation, not
  silent omissions.

## Workflow

0. **Scope first:** answer the three scoping questions (что тестируем / что
   автоматизируем / на какие блоки разбиваем) and fix the answers in the header
   and the SET skeleton.
1. Fetch the BT page; reconstruct nested tables; inventory verification areas
   → sets with prefixes and the document skeleton.
2. Per set: the **«Четыре универсальных вопроса»** block (per
   `effective-test-checks`, scoped to the set); extract variants and expected
   results with sources; unknowns → `Q-N` in the standard format.
3. Choose the parameterization form per set (1 or 2); write the invariants.
4. Assign priorities (P0–P3), fill risks; mark stop-crane cases (expectation
   depends on an open `Q-N`) — they are **listed, not automated**; a soft
   assertion "until clarified" is a stop-crane violation, not a workaround.
5. Self-check: every BT section covered or explicitly «не покрываем»; no
   duplicate equivalence classes; every case has an expectation source; GWT
   written for critical cases.
6. Save the document, show summary + open questions, **stop for approval**
   (остановка 1 of the unified flow). After approval, automation follows
   `creating-qaravai-testo-tests`.

## Typical mistakes

- Cutting blocks along dev-task boundaries: cross-task behaviors (aggregated
  validation, value transfer into the report) then fall between tasks or get
  duplicated. Blocks are by verification area; tasks deliver blocks.
- Inventing new case IDs on each revision, renumbering, or repurposing IDs —
  breaks references from Q, Jira, Allure, Bugston.
- Open questions buried in prose notes instead of the questions table
  (addressee, priority, answer variants, affected cases).
- Asking a `Q-N` for what the sources already answer (story/epic key,
  terminology, standard behavior) — the agent resolves those itself from the
  sources; a `Q-N` is for an unknown expected result, not for missing
  metadata.
- Automating a case whose expectation depends on an unanswered question, or
  asserting something deliberately soft «until confirmed».
- Designing from the mangled Confluence table instead of reconstructing rows.
- Mixing beyond-BT guesses into the case tables.
- Hardcoding environment/dictionary values (budget limits) instead of reading
  them at run time.
- Asserting displayed text instead of the internal numeric value and cell
  type; asserting by row order instead of by key.
- Forgetting negative-control fixtures (excluded data must be non-zero).
- Missing priorities, risks or the QA-handle backlog → automation stalls later.

## Additional resources

- `creating-qaravai-testo-tests/before_create_tests.md` — unified flow, `Q-N`
  standard, stop-crane, priority scales, ID discipline.
- `effective-test-checks` — four universal questions, case quality rules,
  verdict discipline.
- `test-data-preparation` — per-block data sources, fixtures, cleanup.
- `api-test-architecture` (S7) — TableTest form in code.
- `test-design-techniques` — EP/BVA/decision tables for BT gaps.
