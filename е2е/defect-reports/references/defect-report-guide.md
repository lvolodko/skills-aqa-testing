# Defect report guide

Detailed reference distilled from the chapter “Defect reports” (Software Testing.
Base Course, S. Kulikov). Covers terminology, lifecycle, fields, good properties,
workflow and typical mistakes with bad/good examples.

## 1. Terminology

| Term | Definition |
|------|------------|
| Error, mistake | A human action that produces an incorrect result. |
| Defect, bug, problem, fault | A flaw in a component or system that can cause it to fail to perform its required function. |
| Interruption | A suspension of a process caused by an event external to it; the process can be resumed. |
| Failure | A deviation of the component or system from its expected delivery, service or result. |
| Anomaly | Any condition that deviates from expectations based on requirements, specifications, design documents, user documents, standards, or someone's perception or experience. |
| Incident, deviation | Any event that requires investigation. |
| Actual result | The behavior produced or observed when a component or system is tested. |
| Expected result | The behavior predicted by the specification or another source under specified conditions. |
| Defect report, bug report | A document reporting a flaw that can cause the component or system to fail. |

Chain: a human **error** produces a **defect** in code or a document; if executed,
the defect may lead to a **failure**. An **interruption** is a separate notion:
a resumable suspension caused by an external event, not a failure. Failures can
also be caused by external conditions (for example, electromagnetic interference).

Working rule for reports: the observed actual result deviates from the expected
result, and the expected result cites its source — requirements, specifications,
contract, other documentation, BA answer. No source → no defect is filed: open
question `Q-N` or an observation marked `HYPOTHESIS` (see `two-layer-format.md`).

Consequence: defects exist in code, documentation, architecture and design,
application and test environment settings — anywhere, not only in code.

## 2. Purposes of a defect report

1. Inform the team and stakeholders: describe the nature of the problem.
2. Prioritize: identify the risk and the desired fix timeframe.
3. Promote elimination: give details for understanding, plus cause analysis and
   recommendations where possible.

A good report can save a developer hours; a bad one can make even its author
wonder what was meant.

## 3. Lifecycle

Typical states (names and transitions are tool-specific):

| State | Meaning |
|-------|---------|
| Submitted (new) | Initial state right after creation; some tools allow drafts. |
| Assigned | Someone is responsible for the fix (team lead, team, volunteer, or rules). |
| Fixed | The corrective action is done. |
| Verified | The tester confirmed the defect is fixed; usually the author, sometimes another tester. |
| Closed | No further action planned; can still be reopened. |
| Reopened | The defect still reproduces on the build where it should be fixed. |
| Deferred | Fixing is not reasonable now, but the situation may improve later. |
| To be declined | The report is submitted for rejection. |
| Declined | Rejected with one of the resolutions below (in tools that use it instead of Closed). |

Typical resolutions on closing or declining:

- **Not a defect** — the application works as it should.
- **Duplicate** — already described in another report.
- **Unable to reproduce** — developers could not reproduce it.
- **Won't fix** — the defect exists, but it was decided not to fix it.
- **Cannot be fixed** — the cause is outside the team's control (OS, hardware).

Some tools distinguish Verified from Closed: Verified may still need discussion
or checks in new builds, while Closed means “done with it”. Others merge them.
JIRA uses its own flow: Open → In progress → Resolved → Closed, with Reopen.

## 4. Fields in detail

### Identifier

A unique value for cross-references. May be a plain number or a structured id
with a prefix, suffix, component or requirement reference.

### Summary

Must answer: what happened, where, under what circumstances. A good example:

> Нет логотипа на странице приветствия, если пользователь — администратор

- What: «нет логотипа».
- Where: «на странице приветствия».
- Under what circumstances: «если пользователь — администратор».

Requirements to the Summary:

- as brief as possible, but sufficient to understand the problem;
- answers what / where / under what circumstances (as applicable);
- fits on one screen in tools that truncate the field;
- includes the environment when necessary;
- does not duplicate or resemble other summaries;
- is a complete, grammatical sentence.

Algorithm:

1. Write a detailed description regardless of length.
2. Remove everything unnecessary, keep important details.
3. Pick the words answering what / where / under what circumstances.
4. Form a complete grammatically correct sentence.
5. Shorten it (synonyms, common abbreviations). The report language stays Russian (see SKILL.md).

Worked examples:

| Situation | Summary |
|-----------|---------|
| “About product” field must allow 250 characters, no limit exists | Нет проверки максимальной длины поля «О товаре» |
| Opening an empty file crashes the client and loses server-side data | Падение клиента и потеря данных при открытии повреждённых/пустых файлов |
| Russian text periodically becomes question marks | Неверное отображение русского текста при недоступности внешних шрифтов |

### Description

Contains detailed information and, mandatorily when possible:

- **Act** — actual result;
- **Exp** — expected result;
- **Req** — reference to the requirement.

Example:

> Нет логотипа на странице приветствия, если пользователь — администратор.
> Act: логотип отсутствует в левом верхнем углу страницы.
> Exp: логотип отображается в левом верхнем углу страницы.
> Req: R245.3.23b.

Unlike the one-sentence Summary, the Description can and should be detailed. If
the same problem occurs in several places, list them here. It is best to start
filling the report with this field: it reveals details and suggests the Summary.

### Steps to reproduce (STR)

Similar to test case steps, but with maximum specificity: concrete input values,
file names, sizes, encodings, paths, accounts. Missing details can make the defect
irreproducible.

- Preparations belong to Preconditions or the first step, not to a replay from
  application start.
- Do not include irrelevant exactness (drive letters, arbitrary file sizes)
  unless it affects reproduction.
- The last step usually states the observed defect.

### Reproducibility

Only two values: **Always** and **Sometimes**. “Sometimes” means the real cause
was not found. Consequences:

- the tester spends time proving the defect exists;
- the developer cannot be sure the fix works;
- the verifying tester can only trust the developer's word.

Investigate once until the defect becomes always reproducible.

### Severity

Degree of damage caused by the defect:

| Level | Meaning | Examples |
|-------|---------|----------|
| Critical | Catastrophic consequences at scale | Data loss, secret disclosure, key functionality down |
| Major | Significant inconvenience for many users in typical work | Clipboard inaccessible, common shortcuts fail, restart needed in typical scenarios |
| Medium | Small effect on typical scenarios and/or a workaround exists | Dialog not closing on OK/Cancel, Duplex setting not saved, sorting direction mixed up |
| Minor | Rarely noticed by a small share of users, almost no effect | Typo in a deep menu item, awkwardly placed window, inaccurate copy time |

### Priority

How quickly the defect must be fixed:

| Level | Meaning |
|-------|---------|
| ASAP | Fix as quickly as possible; from the nearest build to minutes, depending on context |
| High | Fix out of turn: already disruptive or will be soon |
| Normal | Fix in the general order; most defects |
| Low | No significant quality impact in the foreseeable future |

Severity and priority are independent. Severity follows from the defect and the
project; priority only makes sense in a specific situation. Water is critical for
life, but the priority of drinking it is highest only in a desert.

Combination examples:

| | Critical severity | Minor severity |
|--|-------------------|----------------|
| **ASAP priority** | Security holes in active banking software | Damaged corporate logo on the corporate website |
| **Low priority** | Early-stage project: a situation where user data could be lost | Several typos in the user manual that do not change the meaning |

### Symptom

No universal list; typical values:

- **Cosmetic flaw** — visible interface defect without functional impact.
- **Data corruption/loss** — data corrupted, destroyed or not saved.
- **Documentation issue** — the defect is in documentation, not the app.
- **Incorrect operation** — an operation is performed incorrectly.
- **Installation problem** — during installation or configuration.
- **Localization issue** — missing or wrong translation.
- **Missing feature** — a function does not work or is unreachable.
- **Scalability problem** — no expected gain from more resources.
- **Low performance** — operations take unacceptably long.
- **System crash** — the app stops working or loses key functions.
- **Unexpected behavior** — atypical behavior during a typical operation.
- **Unfriendly behavior** — inconvenience (e.g. OK/Cancel order differs).
- **Variance from specs** — hard to classify otherwise, but the app deviates from
  requirements.
- **Enhancement** — not a defect: the app works as specified, but could improve.

One defect may have several symptoms. If only one can be chosen, take the most
descriptive or the most dangerous: “no confirmation on overwrite” leads to data
loss, so choose data loss over unfriendly behavior.

### Workaround

Whether an alternative workflow reaches the goal, e.g. Ctrl+P fails but printing
via the menu works. Defects without a workaround usually get a higher priority.

### Comments and attachments

Comments hold anything useful that does not fit other fields. Do not write
“I recommend fixing it” — it is noise.

Attachments:

- if in doubt, attach;
- always attach problem artefacts (files the app mishandles);
- screenshots: capture the active window (Alt+PrintScreen), crop the excess, mark
  the problem area; a sequence of screenshots named in order can replace a video;
- JPG for space, PNG for accuracy;
- video: keep only the relevant fragment;
- never host artefacts on third-party services — availability expires, and it
  discloses confidential information. Store them in the defect management system
  or embed them into the document.

## 5. Good defect report properties

1. **All fields filled accurately and correctly.** Typical failures: missing
   important fields; insufficient information (“The app sometimes converts some
   files incorrectly”); incorrect data (bad copy-paste, no proofreading); a
   “defect” in functionality not yet ready for testing; jargon; criticism of
   colleagues; missing a detail critical for reproduction; wrong severity or
   priority; missing screenshots or artefacts; illiterate language.
2. **Proper technical language** — same as for requirements and test cases.
3. **Specific STR** — specificity is preferred; better too detailed than
   irreproducible.
4. **No unnecessary actions or lengthy descriptions** — one precise step beats
   four obvious ones; preparations go to Preconditions.
5. **No duplicates** — search the tracker; write informative summaries; use
   components, requirement links and tags; include application messages in the
   description; attend clarification meetings; extend an existing report instead
   of creating a new one.
6. **Clarity** — Act, Exp and Req leave no doubt that this is a defect.
7. **Traceability** — component, functions, requirements, test cases, related and
   dependent defects, tags.
8. **Separate reports for each new defect** — one defect per report; a new defect
   gets a new report, not a reopened old one. Many projects restrict moving
   reports from Closed to Reopen for this reason.
9. **Follow layout templates and traditions** — read existing reports; traditions
   differ even between teams.

Bad vs good description:

> Bad: When it's as if we want to remove a folder with something inside it, it
> doesn’t ask if we want to.
>
> Good: No confirmation request when deleting a non-empty subdirectory in the
> SOURCE_DIR directory. Act: … Exp: … Req: UR.56.BF.4.c.

## 6. Workflow for an effective report

1. **Understand the problem.** Describe the nature, not the appearance. Example:
   “Files outside SOURCE_DIR are processed” (without understanding) vs “The app
   does not distinguish between files and symbolic links to files” (with
   understanding, with concrete cases a) and b)).
2. **Reproduce the defect** — also tells you the Reproducibility and separates a
   real defect from a momentary infrastructure failure.
3. **Check for duplicates.**
4. **Formulate “what was done / what was the result / what was expected”.** This
   prepares STR, Act and Exp, and makes the defect verifiable and obvious to
   developers, removing unnecessary communication.
5. **Fill the fields, starting with Description.** If data is missing — research;
   if still missing, explain the gap in a text field or choose the closest value
   (or “unknown” where available).
6. **Reread the report.**
7. **Reread it again** — you missed something in step 6.

After submission, explore the same area: defects come in groups.

## 7. Typical mistakes

### Layout and wording

| Mistake | Example / note |
|---------|----------------|
| Bad summaries | «Неожиданное прерывание», «Найдено 19 элементов», «Неинформативная ошибка», «Нет реакции на клавишу „Enter“» |
| Summary equals Description | For complex behavior write three texts: brief Summary, detailed Description, short final STR step |
| No Act / Exp / Req | Reader cannot tell whether the behavior is wrong; the report gets “not a defect” |
| Quotes and proper names ignored | “The record disappears on mouseover” instead of “The ‘Record’ field disappears…” |
| Vague phrasing | “Search does not work by Enter button”, “The default for field where to search is +” |
| Superfluous STR | Replaying the app from start, irrelevant exact values |
| Whole-screen screenshots, problem not marked | Use Alt+PrintScreen, crop, circle or arrow the problem |
| Artefacts on third-party services | Availability expires; confidentiality breach |
| “I will write it later” | Details and sometimes defects are forgotten; write right away |
| Spelling and punctuation | Proofread before submitting |

### Logical

| Mistake | Note |
|---------|------|
| Imaginary defect | Expected behavior invented; not in requirements |
| Advanced feature as defect | E.g. the app runs on an OS not declared supported — usually not a defect |
| Wrong Symptom | Annoying for grouping, easy to fix |
| Underestimated / overrated severity or priority | Discuss at clarification meetings; low values stall the report |
| Focus on minutiae | A cosmetic typo reported from an error dialog while user data was lost |
| Technical illiteracy | “The number of files found does not correspond to the actual nesting depth of the directory” |
| Too much irrelevant STR detail | Weather and exchange rate are not reproduction steps |
| Missing critical STR detail | Spaces in the path, RAM limits, NULL roles — details that took days to reproduce |
| Ignoring sequential defects | A defect caused by another defect is still a defect; describe both |

## 8. Tool field sets (for orientation)

- **JIRA**: project, issue type, summary, description, priority, environment,
  components, affects/fix versions, assignee, reporter, labels, links, attachments.
- **Bugzilla**: product/component, version, hardware, OS, priority
  (highest…lowest), severity (blocker, critical, major, normal, minor, trivial,
  enhancement), status (unconfirmed, confirmed, in progress), assignee, CC,
  deadline, alias, URL, depends on, blocks.
- **Mantis**: category, reproducibility (always, sometimes, random, have not
  tried, unable to reproduce, N/A), severity (block, crash, major, minor, tweak,
  text, trivial, feature), priority (immediate…none), profile, platform, OS and
  version, product version, summary, description, steps to reproduce,
  additional information, upload file, view status (public/private).
