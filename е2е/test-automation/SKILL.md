---
name: test-automation
description: >-
  Covers the test automation approach — when it pays off, advantages and risks,
  ROI and payback, high/low efficiency areas, specifics of automated test cases,
  data sources and automation technologies (particular solutions, DDT, KDT,
  frameworks, record and playback, BDD). Use when the user asks about automation
  strategy, ROI, disadvantages, automatable cases, flaky tests, or automation
  technologies at a high level. Trigger words: автоматизация тестирования,
  стратегия автоматизации, стоит ли автоматизировать, flaky, ROI автоматизации,
  ограничения автоматизации, DDT, KDT, BDD, особенности тест кейсов.
---

# Test automation

## Overview

Automated testing is a set of techniques, approaches and tools that exclude a
person from some tasks in the testing process. It is not a magic button:
automation is a **project within a project** with its own requirements, plan,
code and support cost. The effect comes neither immediately nor always.

Automation raises coverage by executing cases that were not feasible before,
repeating cases with many data sets, and freeing people for intellectual work.

## When to Use

- Decide whether a case or area is worth automating.
- Evaluate automation ROI and payback.
- Prepare a manual case for automation.
- Choose an automation technology or data strategy.
- Discuss stability, waits, independence and assertions of automated checks.

For manual case design details → `effective-test-checks`.
For writing e2e in this repo (testo + qaravai) → skill `creating-qaravai-testo-tests`.

## Economics: does automation pay off

Evaluate four factors first:

1. Manual execution time vs automated execution time — the bigger the gap, the
   more profitable automation is.
2. Number of times the same cases are repeated — the more, the more time saved.
3. Time for debugging, updating and supporting automated cases — the hardest to
   estimate and the biggest threat to success; estimate with the most experienced
   people.
4. Availability and workload of the specialists who will build and maintain it.

Quick estimate of the benefit ratio:

```text
A = (N · T_manual) / (N · T_run_and_analyse + T_development_and_support)

N — planned number of builds
T_manual                 — manual development, execution and analysis per build
T_run_and_analyse        — automated execution and analysis per build
T_development_and_support — automated case development and support, once
```

Example: 30 h manual vs 5 h automated per build and 300 h of development → by the
12th build automation pays back, from the 13th it brings benefit.

Practical rule: do not automate under a deadline that will not let you finish and
maintain the result. Better to test something manually than to ship empty or
unfinished automation.

## Advantages

- Execution speed exceeds human capabilities by orders of magnitude.
- No human factor: no fatigue, inattention or guaranteed comparison errors.
- Cases that are beyond human capabilities: performance, high-precision checks,
  huge volumes.
- Collecting, storing, aggregating and presenting enormous amounts of data.
- Low-level actions with the application, OS and data channels, including
  emulating typical events (low RAM, CPU limits) and recording the reaction.

## Risks and disadvantages

- Highly skilled personnel are required; automation is a project within a project.
- Development and support of cases and infrastructure take a long time; major
  changes may require redoing everything from scratch.
- Careful planning and risk management are mandatory, otherwise the project
  suffers.
- Commercial tools are expensive; free analogues do not always solve the tasks.
- There are thousands of tools, which complicates strategy and requires training
  or hiring.
- Flaky suites erode trust and hide real defects.
- Weak oracles (“looks fine”) cannot be automated well.

Details: [references/automation-limits.md](references/automation-limits.md).

## Areas of high efficiency

- Regression testing: the number of cases grows with every build.
- Installation testing and test environment setup.
- Configuration and compatibility testing: the same cases on many platforms.
- Combinatorial techniques, including domain testing: generate and run
  combinations instead of typing them by hand.
- Unit and integration testing: thousands of atomic checks, invisible at the UI
  level.
- Security testing: many checks where nothing can be missed.
- Performance testing: load intensity and parameter collection beyond humans.
- Smoke testing of large systems.
- Applications or parts without a graphical interface (services, servers,
  libraries, console tools).
- Long, routine, tedious operations requiring high attention.

## Areas of low efficiency

- Planning, test case development, writing defect reports, result analysis and
  reporting — the computer does not think.
- Functionality that only needs to be tested a few times: the cost will not pay
  off.
- Low abstraction level of available tools: too much code with errors in the
  cases themselves.
- Poor logging / technical data collection: you get “something is broken
  somewhere”.
- Unstable requirements: you will redo a lot.
- Complex combinations of many technologies: high complexity, low reliability.
- Planning or manual testing problems: automation of chaos produces automated
  chaos.
- Time constraints and missed deadlines: automation only consumes resources at
  first.
- Areas requiring human evaluation: usability, accessibility.

## How automated cases differ from manual ones

| Manual case | Automated case |
|-------------|----------------|
| “Check that it looks right” | Assertions are explicit and machine-checkable |
| Tester improvises data | Data is created and cleaned in code |
| Soft preconditions OK | Setup and teardown are deterministic |
| One-time env click-through OK | No hidden shared mutable state |
| Evidence is notes/screenshots | Failures need clear messages and artifacts |

Specifics of automated cases:

- Expected result is described precisely (title, fields, elements, exact values).
- The case is tool-agnostic and platform-agnostic: no `clickAndWait`, no
  `WM_CLICK` for a single platform.
- Timing is explicit: wait for a state (`list enabled`), not “the list appeared”.
- No hardcoding and magic values; values are named and meaningful.
- The most universal ways of interaction are used (typing instead of sending
  `WM_KEY_DOWN`).
- The case is independent: it does not rely on cases executed before.
- Know the tool's documentation: a wrong command turns a check into a **false
  positive** — a case that passes while the application is broken.
- Never replace a check with an action (verify the value, do not change it).

Details and bad/good pairs: [references/automation-case-notes.md](references/automation-case-notes.md).

## Data for automated cases

Manual preparation does not scale to 50–500 runs. Sources:

- random values and random elements from a set;
- generated data according to an algorithm (ranges, random strings, growing file
  sizes);
- external sources: database, web service;
- collected working data produced by real users;
- manual generation — still relevant, e.g. 10–100 e-mail addresses by hand are
  faster than writing a generator.

## Technologies

| Approach | Essence | Main drawback |
|----------|---------|----------------|
| Particular solution | A small program for one unique task | No reuse, “artisanal”, hard to support |
| Data-driven (DDT) | Input data and expected results live outside the case | Case logic still hard-coded |
| Keyword-driven (KDT) | Behaviour is described by keywords outside the case | Complex, needs skilled staff |
| Frameworks | Combine DDT, KDT and particular solutions at high abstraction | Own project, migration risk |
| Record and playback | Tool records tester actions and replays them | Linear code, no conditions, low reliability |
| Behaviour-driven (BDD) | Business scenarios via given-when-then | Misses low-level details |

**Functional decomposition** underlies almost every technology: a high-level
action is split into reusable low-level subfunctions (find field, fill field,
find button, click button).

Overview and pros/cons: [references/technologies.md](references/technologies.md).

## Skills and team

Automation requires programming and testing knowledge plus, often, OS, network,
server and database administration. Technologies change very fast, so high
learnability matters. Automation is done by the most qualified people, who cannot
do other tasks at the same time — plan their workload.

## Workflow

1. Confirm the case or area is worth automating; check the economics and
   [automation-limits.md](references/automation-limits.md). A case whose expected
   result depends on an open question `Q-N` is not automated (stop rule).
2. Rewrite steps into arrange → act → assert with stable selectors or contracts.
3. Apply [automation-case-notes.md](references/automation-case-notes.md).
4. Pick a technology and data strategy; do not over-engineer a unique task.
5. If implementing in this repo's Go e2e style, switch to
   `creating-qaravai-testo-tests`.

## Checklist

- [ ] Case is regression-worthy and repeated enough to pay back maintenance
- [ ] Not in a low-efficiency area (deadline, unstable UI, judgment only)
- [ ] Expected result is machine-checkable
- [ ] Expected result does not depend on an open question `Q-N` of any priority
      (stop rule, «стоп-кран»: `creating-qaravai-testo-tests/before_create_tests.md`,
      item 4 of «Единый поток»); accepting the risk does not lift it
- [ ] Waits are condition-based, no fixed sleeps
- [ ] No hardcoding or magic values
- [ ] Case is independent and leaves no shared dirty state
- [ ] Failure messages and artifacts are useful
- [ ] Data generation strategy defined

## Additional resources

- Limits, risks, efficiency, ROI: [references/automation-limits.md](references/automation-limits.md)
- Case design for automation: [references/automation-case-notes.md](references/automation-case-notes.md)
- Technologies and beyond-testing automation: [references/technologies.md](references/technologies.md)
