---
name: requirements-testing
description: >-
  Reviews documentation and requirements for testability — requirement levels and
  types, constraints and business rules, the ten good requirements properties,
  requirements testing techniques, question wording and typical mistakes in
  analysis. Use when the user asks about testing documentation, requirements
  review, acceptance criteria quality, constraints, or typical requirements
  errors. Trigger words: тестирование документации, тестирование требований,
  ограничения, constraints, типичные ошибки требований, atomicity, traceability.
---

# Testing documentation and requirements

## Overview

A requirement is a description of what functions and under what conditions an
application has to perform while solving a useful task for the user. Requirements
are the baseline for design, implementation and testing: if they are wrong, the
implementation is wrong.

Why test them early:

- An error found at the requirements stage costs changing a couple of words; found
  in operation, it may destroy the project. The cost of fixing grows roughly by an
  order per phase.
- About ½ to ¾ of all software problems originate in requirements.
- Requirements testing is static testing: it does not execute the product.

## When to Use

- Review a PRD, SRS, user story, use case, API contract or spec.
- Check acceptance criteria quality.
- Classify requirements and check constraints and business rules.
- List and explain typical documentation/requirements mistakes.
- Formulate questions to the customer or analyst.

Not for writing full case matrices → `effective-test-checks`.
Not for STLC theory → `software-testing-fundamentals`.

## Documentation to review

- **Product (development) documentation** — used by the team: project management
  plan and test plan, PRD/FSD/SRS, architecture and design, test cases and suites,
  technical specifications (DB schemas, algorithms, interfaces).
- **Project documentation** — broader: product documentation plus user and
  accompanying documentation (help, install and usage guides, licence agreements)
  and the market requirements document (MRD).

Anything created during development can be treated as documentation: whiteboard
sketches, letters, chat messages.

## Levels and types

| Level | Artifact | Example |
|-------|----------|---------|
| Business | Vision and scope | “A tool that shows the best exchange rate in real time” |
| User | Use cases, user stories, scenarios | “On first login the license agreement is displayed” |
| Business rules | Domain rules | “An article is published only after editor approval” |
| Quality attributes | Project-specific non-functionals | “Ready for a new command within one second” |
| Functional | System behaviour, including what it must not do | “Check free disk space during installation” |
| Non-functional | Properties: reliability, security, performance | “Memory must never exceed 2 GB” |
| Constraints | Limits on design and implementation | “Flash must not be used”, “800×600 … 1920×1080 without scrolling” |
| External interfaces | Interaction with other systems | “JSON over AJAX”, “RFC3207 SMTP over TLS” |
| Data | Structures and data | “Operational table, archived monthly” |

Details and review questions: [references/requirement-types.md](references/requirement-types.md).

## Good requirements properties

| Property | Question |
|----------|----------|
| Completeness | Is everything necessary present, nothing omitted as “obvious”? |
| Atomicity | Can it be split without losing completeness? Does it describe exactly one situation? |
| Consistency | No internal or cross-document contradictions; same terms for the same object |
| Unambiguousness | Only one objective interpretation; no subjective words like “fast”, “user-friendly” |
| Feasibility | Technologically and budget-wise implementable |
| Obligatoriness and up-to-date state | No “just in case” requirements; obsolete ones removed |
| Traceability | Vertical (between levels) and horizontal (to tests, design, code) |
| Modifiability | Easy to change without breaking other properties |
| Ranked for importance, stability, priority | All three are set and correct |
| Correctness and verifiability | Accurate, verified by objective tests |

Typical problems, detection and fixing for each property:
[references/good-properties.md](references/good-properties.md).

## Testing techniques

- **Peer review**: walkthrough (author shows the work; fastest and cheapest),
  technical review (team of experts by area), inspection (formal, documented,
  costly).
- **Questions**: reusing elicitation techniques, asking the customer or
  experienced colleagues. Bad questions provoke useless answers (“How quickly?”);
  good ones ask for a measurable criterion, a range and the purpose.
- **Test cases and checklists**: if you cannot think of any check idea, this is a
  red flag for the requirement.
- **Researching system behaviour**: mentally simulate the user across a whole set
  of requirements to find undescribed variants.
- **Figures and graphical representation**: diagrams, mind maps, UML reveal gaps
  and inconsistencies.
- **Prototyping**: quick UI sketches clarify requirements and validate solutions.

Details and good/bad question examples:
[references/testing-techniques.md](references/testing-techniques.md).

## Workflow

> In the e2e flow (`creating-qaravai-testo-tests/before_create_tests.md`) open
> questions are written per that file's standard «Открытые вопросы: стандарт
> формулировки» (quote → gap → question → addressee → options with
> consequences → TC impact → priority → closure status); the question guidance
> below applies outside that flow.

1. Identify the artifact (story, API spec, UI brief, policy) and its level.
2. Classify items with [requirement-types.md](references/requirement-types.md)
   (business / user / business rules / quality attributes / functional /
   non-functional / **constraints** / interfaces / data).
3. Check the ten properties above ([good-properties.md](references/good-properties.md)).
4. For **every int-like / numeric field**, split **format** vs **range**. Default
   BVA candidates for any int: min, max, `0`, sign (negative). Missing in the doc
   → open a question, not a guessed BVA case.
5. If implementation is available, compare validation tags / checks (`required`,
   `gtz`, …) with the doc: code-only, doc-only, or neither (question) / both
   (aligned).
6. Formulate questions that can improve the requirements (see
   [testing-techniques.md](references/testing-techniques.md)); quote the exact
   fragment you ask about.
7. File findings using the output format below; call out typical errors from
   [references/typical-errors.md](references/typical-errors.md).
8. Only then propose test conditions or hand off to `effective-test-checks`.
   Do not invent ranges or business rules.

## Output format for findings

```text
Location: <section / ID / quoted fragment>
Issue: <property violated or mistake name>
Problem: <what is wrong and why it matters>
Suggestion: <how to make it testable / a precise question to the author>
```

## Typical mistakes in analysis and testing

Working with the document:

- Do not change the file format, layout or structure without agreement; use
  tracked changes and comments in Word, do not save requirements as PDF or images.
- Do not add notes about requirements that are fine — noise hides real problems.
- Do not repeat the same comment in many places; put it once and cross-reference.
- Always indicate the exact place the question refers to (select the text or quote
  it); do not describe a footnote/figure problem in an unrelated section.
- Do not edit requirements silently; mark changes and prefer suggestions.
- Keep comments short, well laid out and proofread.

Questions and wording:

- Avoid questions that show missing terminology (“what is a checkbox?”) or ask
  “what is X?” instead of “what do you mean by X?”.
- Ask measurable criteria, ranges, purposes and alternatives — not “how quickly?”
  and “what if it’s not fast?”.
- Do not ask “what happens if we do it?” about an unfeasible requirement.
- Do not criticize the text or its author; avoid unjustified “it can’t be done”.
- Explain the problem (“ambiguous” alone tells the author nothing); list both
  sides of an inconsistency.

Level mistakes:

- Do not put technical details into business requirements.
- Do not duplicate business requirements at the user level; use links.
- Product requirements must be detailed and structured.

Full list with examples: [references/typical-errors.md](references/typical-errors.md).

## Checklist

- [ ] Acceptance criteria are observable and verifiable
- [ ] Every requirement is atomic and consistent with the rest
- [ ] Ambiguous words replaced by numbers, formulas, standards or references
- [ ] Constraints and business rules identified (or explicitly absent)
- [ ] Traceability: IDs, cross-references, links to tests
- [ ] Importance, stability and priority ranked
- [ ] Negative / error paths mentioned or explicitly out of scope
- [ ] Terms defined once
- [ ] Every int/numeric field: format **and** BVA candidates asked (min, max, `0`,
      sign/negative, empty, fraction, units, error text)
- [ ] Format-only docs are not treated as “any value allowed”
- [ ] Code validation tags compared to requirements when code is in scope
- [ ] Findings are precise questions, not guesses; changes are marked, not silent

## Additional resources

- Requirement levels and types: [references/requirement-types.md](references/requirement-types.md)
- Good properties, detection and fixing: [references/good-properties.md](references/good-properties.md)
- Testing techniques and question wording: [references/testing-techniques.md](references/testing-techniques.md)
- Typical mistakes: [references/typical-errors.md](references/typical-errors.md)
