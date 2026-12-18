---
name: software-testing-fundamentals
description: >-
  Covers the testing life cycle (STLC), main testing principles, types and
  directions of testing, and a definitions handbook. Use when the user asks about
  STLC, SDLC vs STLC, testing principles, test levels/types, smoke/sanity/regression,
  verification/validation, or glossary definitions. Trigger words: жизненный цикл
  тестирования, принципы тестирования, виды тестирования, справочник определений.
---

# Software testing fundamentals

## Overview

Agent reference for four topics only:

1. Testing life cycle (STLC)
2. Main testing principles
3. Types and directions of testing
4. Definitions handbook

Do not invent extra topics. Read the linked reference when the user asks about that area.
The goal of testing is to **reduce the risk** of unexpected product behavior for users and the
business, not to "prove there are no bugs".

Before advising, if it is not obvious, clarify: what is tested (API, UI, DB, integration); the
goal (find bugs, confirm a release, regression, learning); whether requirements / DoD /
acceptance criteria exist; the SDLC stage (development, release candidate, production).

## When to Use

- Explain STLC phases, artifacts, or how testing fits SDLC
- Apply or list the main testing principles
- Classify a check by level, type, or direction
- Look up a standard testing term

For requirements/documentation review → `requirements-testing`.  
For test design techniques (EP, BVA, decision tables, state, pairwise) → `test-design-techniques`.  
For checklist / case / suite format and execution verdicts → `effective-test-checks`.  
For defect reports → `defect-reports`.  
For automation → `test-automation`.

## Workflow

1. Identify which of the four topics the question matches.
2. Open the matching reference below.
3. Answer the user in Russian using that material (English terms in brackets where useful); keep answers concise.
   When choosing how to check something, name the **level** and the **type** with 1–2 sentences
   of "why", and the minimal set: smoke → key functionality → risk-based regression.
4. If the user needs cases or bugs, hand off to the skill named above.

## Checklist

- [ ] Topic mapped to one of: STLC / principles / types / glossary
- [ ] Correct reference file used
- [ ] No unrelated advice (design techniques, automation stack details)

## Additional resources

- Testing life cycle: [references/stlc.md](references/stlc.md)
- Main testing principles: [references/principles.md](references/principles.md)
- Types and directions of testing: [references/test-types.md](references/test-types.md)
- Definitions handbook: [references/glossary.md](references/glossary.md)
