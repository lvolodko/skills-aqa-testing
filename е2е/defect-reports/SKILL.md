---
name: defect-reports
description: >-
  Writes and reviews defect and bug reports — terminology, report anatomy,
  summary wording, steps to reproduce, reproducibility, severity vs priority,
  symptom, good report properties, lifecycle, evidence, and typical mistakes.
  Use when filing, reviewing or improving bugs in a tracker. Trigger words:
  отчет о дефекте, баг-репорт, оформление бага, шаблон бага, defect report,
  bug report, severity, priority, steps to reproduce, дефект,
  жизненный цикл дефекта.
---

# Defect reports

> **Язык баг-репорта — русский** (исключение из общего правила «документы на английском»). ID, имена ручек, полей, таблиц, коды ошибок, логи и цитаты — как в оригинале.

## Overview

A defect report is a document that describes and prioritizes a detected defect
and promotes its elimination. Three purposes:

1. **Inform** the team and stakeholders about the problem.
2. **Prioritize** it: the risk to the project and the desired fix timeframe.
3. **Promote elimination**: give all details needed to understand and fix it,
   ideally with analysis and recommendations.

Super goal: the defect is fixed quickly, and ideally does not recur. A report
that cannot be reproduced or understood costs more than it saves.

## When to Use

- Draft or review a defect ticket.
- Choose severity and priority.
- Turn an intermittent defect into a reproducible one.
- Improve a report before submission.
- Review terminology: error vs defect vs failure.

Not for case/checklist design → `effective-test-checks`.
Not for requirements review → `requirements-testing`.

## Facts to collect when data is missing

1. Where does it reproduce: stage/URL, branch, version or commit, mesh, client
   (browser, grpcurl, service client)?
2. Is it stable: always, sometimes, once?
3. Are there logs, screenshots, trace_id, request/response, HAR, SQL, gRPC dump,
   Allure or test link?
4. What is the expected behavior from the requirements or contract?

Without steps to reproduce and a concrete expected result, gather facts first —
do not invent them.

## Terminology

| Term | Meaning |
|------|---------|
| Error (mistake) | Human mistake that produces an incorrect result. |
| Defect (bug, problem, fault) | Flaw in an artifact that can cause a failure. |
| Failure | Observable incorrect behavior during execution. |
| Interruption | Suspension of a process caused by an external event; the process can be resumed. Not a failure. |
| Anomaly / incident | Any deviation of the observed condition from the observer's expectations. |

Chain: a human **error** produces a **defect** in code or a document; when executed,
the defect may lead to a **failure**. A defect can live in code, documentation,
architecture, settings or the test environment — anywhere.

What a report records: the observed **actual result** deviates from the **expected
result**, and the expected result cites its source — requirements, specification,
contract, other documentation, BA answer. No source → no defect is filed: ask an
open question `Q-N` or record an observation marked `HYPOTHESIS`
([references/two-layer-format.md](references/two-layer-format.md)). Discuss it with
colleagues and the customer before filing.

## Report anatomy

| Field | Content |
|-------|---------|
| Identifier | Unique id for cross-references. |
| Summary | One sentence: what / where / under what circumstances. |
| Description | Details plus **Act** (actual result), **Exp** (expected result), **Req** (requirement link). |
| Steps to reproduce (STR) | Exact actions and input values; last step states the observed defect. |
| Reproducibility | Always or Sometimes. |
| Severity | Degree of damage to the project. |
| Priority | How quickly the defect must be fixed. |
| Symptom | Typical manifestation (classifies the defect). |
| Environment | Build/version, OS/hardware, client, account/role, URL, time. |
| Workaround | Whether an alternative way to reach the goal exists. |
| Attachments | Problem artefacts, screenshots, video, logs. |
| Comments | Anything useful that does not fit other fields. |

Template: [references/bug-template.md](references/bug-template.md).

### Two-layer structure (recommended for team tickets)

A ticket has two readers: the analyst/manager (needs the essence in business terms, no code)
and the developer (needs exact steps, verbatim Exp/Rep, cause and fix location). Write the
report top-down: **layer 1** — business summary for the analyst, **layer 2** — full technical
report for the developer. Not every finding is a code defect: an uncoordinated contract goes to
the analyst, inherited platform behavior goes outside the task's scope. Templates, hard rules,
scope check and an example: [references/two-layer-format.md](references/two-layer-format.md).

**Publishing to Jira (JIT) is done only by the user.** The agent never creates a bug, comment
or link in Jira itself — not even after approval. The ban covers bugs, comments and links;
updating separate fields of an existing ticket (e.g. How To Test — `ticket-how-to-test`) or
publishing a session report follows its own skill and still needs the user's explicit go-ahead.
The agent prepares a paste-ready file
`.claude/qa/tasks/<KEY>/bugs/BUG-<N>-<slug>.md` (`<N>` — sequential in the task, never reused):

- field block for the Jira form: Summary, Priority/Severity (project scale), Component, Affects
  version / stand, Labels, Links (task key, MR) — one `Field: value` line each, values without
  markup;
- Description in Jira wiki markup (JIT is Jira Server): layer-1 essence at the top, layer-2
  detail below it, code and payloads in `{code}` / `{noformat}`;
- list of attachments to add by hand (file paths, Allure link) — secrets never included.

Language — Russian (technical names as in the source). In chat the agent gives the file path and
the summary line; after the user files the bug, the Jira key can be written into the file.
Session-level summary of many findings → `test-session-report`.

## Summary rules

The Summary answers three questions as succinctly as possible:

- **What happened?** — e.g. «нет логотипа».
- **Where did it happen?** — e.g. «на странице приветствия».
- **Under what circumstances?** — e.g. «если пользователь — администратор».

`Нет логотипа на странице приветствия, если пользователь — администратор`

Requirements: brief but sufficient, fits on screen, does not duplicate other
summaries, is a complete grammatical sentence. Formulate it **last**, after the
Description.

Algorithm:

1. Write a detailed description without length limits.
2. Drop everything unnecessary, keep important details.
3. Pick the words answering what / where / under what circumstances.
4. Turn them into a complete sentence.
5. Shorten it if it is too long (synonyms, common abbreviations).

Example: `Нет проверки максимальной длины поля «О товаре»`,
`Падение клиента и потеря данных при открытии повреждённых/пустых файлов`.

Project-flavored examples: `[AsyncImport] VALIDATION_ERROR не записывается в
Excel при пустом SKU`, `[ListProducts] 500 вместо 3 NOT_FOUND для
несуществующего id`.

Bad: `Неожиданное прерывание`, `Найдено 19 элементов`, `Поиск по всем типам
файлов`, `Нет реакции на клавишу «Enter»`, `Не работает!!!`, `Баг`, `Срочно`.

## Description rules

- Always state **Act** (actual result), **Exp** (expected result) and, when
  possible, **Req** (requirement). Without them the report often gets the
  resolution “not a defect”.
- If the same defect (same cause) appears in several places, list all places in
  one Description instead of opening several reports.
- Explain the **nature** of the problem, not only its external appearance.
- Quote proper names and UI labels: “The ‘Record’ field disappears on mouseover”,
  not “The record disappears on mouseover”.
- Keep one defect per report.

## Steps to reproduce

- Specificity beats generality: exact values, file names, sizes, encodings,
  paths, data sets.
- Put preparations into Preconditions or the first step; do not replay the app
  from scratch.
- Do not add irrelevant details (drive letter, exact file size) unless they are
  causally needed.
- The last step usually contains the defect statement.
- If a detail may matter for reproduction, assume it matters.

## Reproducibility

Only two values: **Always** or **Sometimes**. “Sometimes” means the real cause
was not found, and it complicates everything: the developer and the verifying
tester can never be sure the fix works. Take the time to diagnose once and move
the defect into “Always”.

## Severity vs Priority

**Severity** — how bad the impact is. **Priority** — how soon to fix. They are
independent, like X and Y coordinates.

Book scale:

| Severity | Meaning | Example |
|----------|---------|---------|
| Critical | Catastrophic consequences | Data loss, secret disclosure, key functionality down |
| Major | Significant inconvenience for many users | Clipboard broken, common shortcuts fail |
| Medium | Small effect, workaround exists | Dialog does not close on OK, sorting direction mixed up |
| Minor | Rarely noticed, almost no effect | Typo in a deep menu, awkwardly placed window |

Team/tracker scale (adapt to the project, do not mix with the book scale in one
ticket): **Blocker** — the key scenario cannot be performed, no workaround;
**Critical** — serious loss of function or data, heavy workaround;
**Major** — an important function is broken, a workaround exists;
**Minor** — a local defect, UX or cosmetic effect;
**Trivial** — typos and small UI issues without scenario impact.

| Priority | Meaning |
|----------|---------|
| ASAP | Fix immediately, up to the nearest build |
| High | Fix out of turn, the defect already disrupts or soon will |
| Normal | Fix in the general order (most defects) |
| Low | No significant quality impact in the foreseeable future |

Severity is derived from the defect and the project; priority is situational.
Water is critical for life, but its priority is highest only in a desert.
Do not encode “please hurry” as severity.

## Symptom

Typical values: cosmetic flaw, data corruption/loss, documentation issue,
incorrect operation, installation problem, localization issue, missing feature,
scalability problem, low performance, system crash, unexpected behavior,
unfriendly behavior, variance from specs, enhancement.

One defect may have several symptoms; if the tool allows only one, pick the most
descriptive or the most dangerous one (data loss over unfriendly behavior).
An enhancement is not a defect: the app behaves as specified.

## Good report properties

1. All fields filled accurately and correctly — no gaps, no wrong messages or
   terms.
2. Proper technical language, no jargon, no criticism of people.
3. Specific steps to reproduce, no unneeded or missing details.
4. No duplicates: search first, add new information to the existing report.
5. Clarity: Act / Exp / Req make it obvious that this is a defect.
6. Traceability: component, requirements, related defects, tags.
7. One defect per report; a new defect gets a new report, never a reopened one.
8. Follow the project's template and traditions.
9. Evidence attached: problem artefacts, cropped screenshots with the problem
   marked, trimmed video, logs.
10. Correct severity and priority, defended with arguments.

Details and bad/good examples: [references/defect-report-guide.md](references/defect-report-guide.md).

## Evidence

Attach what exists and is relevant:

- screenshot or video (window only, problem marked);
- logs, `trace_id`, request-id;
- request/response, HAR, gRPC dump, SQL result;
- problem artefacts (files the application mishandles);
- Allure report or test link.

If there is no evidence, say so explicitly (“no logs, reproduced once”) instead of
staying silent.

## What not to write

- Evaluations without facts: “critical!!!”, “totally broken”, “obviously”.
- A guessed root cause as fact (“probably an NPE on line 50”); put it in comments as
  a hypothesis unless a stack trace or proof exists.
- Several unrelated defects in one ticket.
- Expected like “so that it works” without specifics.
- Criticism of colleagues, jargon, emotional language.

## Drafting workflow

0. Detect the defect.
1. Collect the facts; ask for missing environment, steps and evidence. Do not
   invent data.
2. Understand the problem: state the essence in one phrase (“what is wrong with
   the logic”, not “what I saw”); where possible, trace the root cause
   (symptom → intermediate cause → root cause, with a code/data fragment) — a
   symptom without a cause risks a “not a defect” resolution or a wrong fix.
3. Reproduce it; if it reproduces “Sometimes”, document the hypotheses checked
   and why the cause is not established yet.
4. Check whether it is already described (duplicates).
5. Formulate “what was done / what was the result / what was expected”.
   Understanding check: the problem must be stateable three ways — Summary,
   Description, and the last STR line. If it cannot — go back to step 2: you do
   not understand it well enough to file.
6. Fill the fields, starting with Description; Summary is written **last**.
7. Reread and fix inaccuracies, add details.
8. Reread again — you missed something in step 7.

After submitting, explore the same area: defects often come in groups.

## Lifecycle

Typical states: **Submitted → Assigned → Fixed → Verified → Closed**, plus
**Reopened**, **Deferred**, **To be declined → Declined**.

Typical resolutions: *Not a defect*, *Duplicate*, *Unable to reproduce*,
*Won’t fix*, *Cannot be fixed*. State names and transitions differ between tools.

## Typical mistakes

Layout and wording:

1. Bad summary — does not answer what / where / when.
2. Summary and Description are identical.
3. No explicit Act / Exp / Req where they matter.
4. Quotes and proper names ignored, meaning distorted.
5. Vague phrasing (`Search does not work by Enter button`).
6. Superfluous STR or, conversely, missing a critical detail.
7. Screenshots of the whole screen; problem area not highlighted.
8. Artefacts hosted on third-party services (availability and confidentiality).
9. Report written “for later”, details get forgotten.
10. Spelling, punctuation, syntax.

Logical:

1. Imaginary defect — expected behavior invented, not in requirements.
2. Advanced feature treated as a defect (e.g. runs on an unsupported OS).
3. Wrong Symptom value.
4. Underestimated or overrated Severity / Priority.
5. Focus on minutiae instead of the essence (cosmetic typo reported while data
   was lost).
6. Technical illiteracy (`The number of files found does not correspond to the
   actual nesting depth of the directory`).
7. Ignoring sequential defects — a defect caused by another one is still a
   defect.

## Checklist before submit

- [ ] Summary answers what / where / under what circumstances, standalone, unique
- [ ] Environment is specified (stage, version, client, account/role)
- [ ] Steps reproduce the defect with exact data; preparations separated
- [ ] Actual and expected are stated, specific and different from each other; requirement referenced
- [ ] Reproducibility set; “Sometimes” investigated
- [ ] One defect only; duplicates checked
- [ ] Severity and priority justified separately
- [ ] Evidence attached: problem files, marked screenshots, logs / trace_id
- [ ] No jargon or emotions; language proofread

## Additional resources

- Template: [references/bug-template.md](references/bug-template.md)
- Two-layer format for team tickets (analyst + developer layers): [references/two-layer-format.md](references/two-layer-format.md)
- Detailed guide: [references/defect-report-guide.md](references/defect-report-guide.md)
