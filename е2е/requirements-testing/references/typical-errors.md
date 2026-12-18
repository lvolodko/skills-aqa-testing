# Typical mistakes in documentation and requirements

Use this list when reviewing. Prefer citing the mistake name in findings.

## In the requirements themselves

1. **Ambiguous wording** — “fast”, “user-friendly”, “as usual”, “correctly”, “etc.”
   without metrics or examples.
2. **Missing acceptance criteria** — the story describes intent but not how to
   accept it.
3. **No negative paths** — only the happy path; invalid input, auth failures, empty
   states omitted.
4. **Hidden business rules** — rules live in chat or tribal knowledge, not in the
   spec.
5. **Contradictions** — two sections disagree (limits, statuses, roles).
6. **Unverifiable requirements** — success or failure cannot be observed in a test.
7. **Mixed requirements** — several independent behaviors in one ID without
   splitting (atomicity).
8. **Missing actors/roles** — who can do what is unclear.
9. **Missing data constraints** — formats, ranges, uniqueness, defaults, nullability
   absent. For **any int field**, BVA candidates are always min, max, `0`, sign.
   Typical trap: the doc states **format** (integer) but omits **range**.
   Format-only ≠ range agreed; do not invent BVA bounds — ask the business analyst.
10. **No error messages / codes** — API or UI failures undefined.
11. **Scope creep in one sentence** — “and also support X, Y, Z” without priority.
12. **UI without states** — no loading, empty, error or permission-denied states.
13. **Integration assumptions** — external system behavior assumed, not specified.
14. **Unstated non-functionals** — performance and security expected but not written.
15. **Orphan requirements** — no owner, no link to a feature or epic, hard to trace.
16. **Incomplete enumeration** — “export to PDF, PNG, etc.” instead of a full list.
17. **Ambiguous references** — “see above” instead of “see section 123.45.b”.
18. **Wrong detail level** — too technical at the business level, too vague at the
    product level.
19. **Misprints in acronyms** — a meaningful acronym silently becomes another
    meaningful but irrelevant one.
20. **Requirement for the user, not the application** — “the user must be able to
    send a message”; write “the message can be sent”.
21. **Outdated or unranked requirements** — obsolete items kept; no importance,
    stability or priority.

## Mistakes when writing comments and questions

1. **Changing the file format or layout** — replacing text with tables, moving Word
   to Excel, or saving as PDF/images; destroys the author's work. Use tracked
   changes and comments, only with agreement.
2. **Notes that say everything is fine** — “requirements endorsement”; noise that
   hides real problems.
3. **The same problem described in several places** — violates modifiability; write
   once, list the affected requirements, cross-reference.
4. **Comments without the exact place** — no selected text or quote; the comment
   becomes ambiguous or meaningless.
5. **Poorly worded questions** — “How quickly?”, “Any documents?”, “Why?”, “What is
   a checkbox?”, “What is X?” instead of “What do you mean by X?”; or “What happens
   if we do it?” about an unfeasible requirement. See
   [testing-techniques.md](testing-techniques.md).
6. **Very long comments** — one page of requirements turning into 20–30 pages of
   analysis; requirements are unstable, much of the text will become irrelevant.
7. **Criticizing the text or its author** — “bad requirement”, “don’t you see how
   stupid that sounds”, “need to reword”.
8. **Strong statements without justification** — “it can’t be done”, “it’s not
   necessary”; ask about importance and consequences instead.
9. **Naming a problem without explaining it** — “incomplete”, “ambiguous” alone
   tells a non-expert nothing. For inconsistencies, mark both sides and explain the
   contradiction.
10. **Poor question layout** — long solid text instead of a list; typos and grammar
    mistakes in the review itself.
11. **Problem described in the wrong place** — a footnote or figure issue discussed
    in an unrelated section; describe it where it is, except for inconsistencies
    that must be noted in both places.
12. **Misreading “requirement for the user”** — minor wording issues (“the user can
    click any of the buttons”) are not critical defects; fix the wording, do not
    escalate.
13. **Hidden requirement editing** — silent changes to the requirements; the author
    will be surprised later. Mark changes and prefer suggestions.
14. **Analysis that does not match the level** — technical details added to business
    requirements, business requirements duplicated at the user level (use links),
    product requirements left with general phrases.

## Agent rules

- Do not invent missing business rules: no source → «нет информации» + question
  `Q-N`. Assumptions only from the «Допущения по умолчанию» list in
  `creating-qaravai-testo-tests/before_create_tests.md` (price `> 0`, dates `T+N`).
- Turn each finding into a testable rewrite when possible.
- Quote the exact fragment and explain the problem, not only its name.
- Do not start a huge case list until blockers in this list are addressed or
  accepted as risk.
