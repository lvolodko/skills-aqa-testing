---
name: effective-test-checks
description: >-
  Creates checklists, test cases, and test suites; explains logic of effective
  checks; includes typical mistakes; execution discipline — verdicts
  (Pass/Fail/Not tested/Blocked), evidence, form payload checks. Use when
  designing manual or structured cases and suites, or when executing checks and
  assigning verdicts. Technique examples and pairwise sample data live in
  `test-design-techniques`.
  Trigger words: чек-лист, тест-кейс, набор тест
  кейсов, типичные ошибки тест-кейсов, вердикт,
  pass, fail, blocked, not tested, выполнение тестов, evidence.
---

# Checklists, test cases, suites, and effective checks

## Overview

Topics covered here:

5. Checklists, test cases, test suites, and logic of effective checks (+ typical mistakes)
7. Examples of using testing techniques
10. Sample data for pairwise testing

Keep suites small and risk-based. Do not invent extra techniques beyond common black-box set used in the examples.

## When to Use

- Build a checklist or test cases from requirements
- Group cases into a suite
- Show technique examples (EP, BVA, decision table, state transition, pairwise)
- Need pairwise sample parameters/cases

Requirements quality issues → `requirements-testing`.  
Automation readiness → `test-automation`. Stop-crane: a case whose expected result depends fully or partly on an unanswered question `Q-N` of any priority is not automated (`creating-qaravai-testo-tests/before_create_tests.md`, «Единый поток», п. 4).  
Running the checks (verdicts, evidence, Blocked vs Fail) → [references/execution-verdicts.md](references/execution-verdicts.md).

## Checklist vs test case vs suite

| Artifact | Use when | Contains |
|----------|----------|----------|
| Checklist | Fast coverage, experience-based pass/fail items | Short verify items, little/no step detail |
| Test case | Need repeatable steps and clear expected result | Preconditions, steps, expected, data |
| Test suite / set | Run a purposeful group (smoke, regression, feature) | Ordered/grouped cases with shared goal |

## Logic of effective checks

1. One primary objective per case.
2. Observable expected result (oracle).
3. Prefer risk and change impact over volume.
4. Cover positive path, important negatives, and boundaries where ranges exist.
5. Avoid duplicate cases for the same equivalence class unless a new failure hypothesis exists.
6. Suite goal must be explicit (smoke ≠ full regression).

## Test case fields

**E2e flow:** the case format (columns) is defined in `creating-qaravai-testo-tests/before_create_tests.md`, section «Создание тест кейсов», п. 2: ID, Приоритет, Требование (`REQ-…`), Название, Описание, Предусловия, Шаги, Ожидаемый результат, Источник ожидания, Авто/ручной, Автотест. This skill supplies the quality rules for those cases; the minimal field set below applies outside the e2e flow.

| Field | Content |
|-------|---------|
| Title / ID | What is verified + key condition; **business terms from the service** (proto comments, UI, glossary) — not API/DB field names or implementation jargon |
| Requirement | Link to the requirement (`REQ-…`) the case covers |
| Preconditions | Data, roles, system state |
| Steps | Numbered actions |
| Expected result | Observable outcome |
| Expectation source | Where the expected result comes from: REQ, contract, `file:line`, BA answer, default assumption. No source → «нет информации» + question `Q-N` |
| Priority | P0–P3, based on risk (scale defined in `creating-qaravai-testo-tests/before_create_tests.md`, «Логические конфликты») |
| Technique (optional) | EP, BVA, DT, state, pairwise, … |

### Naming rule (Title)

When writing a test case title, use **business terms of the service under test**:

- Prefer wording from proto/OpenAPI field comments, product UI, and the team glossary.
- Say what the user/domain understands («промо, попадающие в KPI», «активный KPI», «скрыть истёкшие»), not raw identifiers (`applied_promos`, `hide_expired`, soft-delete).
- Keep technical names for steps/data notes if needed; the Title stays domain language.
- Same meaning → one canonical term across the suite (do not mix synonyms for one concept).

## Mandatory context block

Before creating test cases, add a **«Четыре универсальных вопроса»** block to the result:

1. **Что это?** — what the object is and its context.
2. **Кому и зачем оно нужно?** — who uses it and why it matters.
3. **Как это используется?** — valid usage scenarios.
4. **Как это может сломаться?** — failure modes and risky assumptions.

This block is mandatory before **each set of test cases** — for a document split into
blocks/suites/SETs (one block per handle or development task), the block is repeated
in front of every set, with answers scoped to that set (users, failure modes and
scenarios of its own subject), not copied from the global one. Before the case
table/checklist of a single-set document one block is enough. If an answer is not in
the requirements, contract, or code, write **«требует уточнения»** and keep an open
question; do not invent it.

## Workflow

1. Add the mandatory **«Четыре универсальных вопроса»** block in front of every set of cases; resolve or record open questions.
2. Extract test conditions from requirements.
3. Choose artifact: checklist vs cases.
4. Apply a technique when inputs are structured; see [technique-examples.md](../test-design-techniques/references/technique-examples.md) (`test-design-techniques`).
5. For many independent parameters, use pairwise sample pattern in [pairwise-sample-data.md](../test-design-techniques/references/pairwise-sample-data.md) (`test-design-techniques`).
6. Group into suites by goal; review [typical-errors.md](references/typical-errors.md).
7. During execution, follow the verdict rules in [execution-verdicts.md](references/execution-verdicts.md) — Pass/Fail only from observed artifacts, and no silent conversion of Blocked into Fail.

## Checklist before delivery

- [ ] Four universal questions answered or explicitly marked as requiring clarification
- [ ] Suite goal stated
- [ ] Expected results are checkable
- [ ] Case titles use service business terms (not API/DB field names or implementation jargon)
- [ ] Typical mistakes reviewed
- [ ] No combinatorial explosion without pairwise/sampling

## Additional resources

- Typical mistakes: [references/typical-errors.md](references/typical-errors.md)
- Technique usage examples (in `test-design-techniques`): [technique-examples.md](../test-design-techniques/references/technique-examples.md)
- Pairwise sample data (in `test-design-techniques`): [pairwise-sample-data.md](../test-design-techniques/references/pairwise-sample-data.md)
- Execution discipline (verdicts, evidence, forms/payload checks): [references/execution-verdicts.md](references/execution-verdicts.md)
