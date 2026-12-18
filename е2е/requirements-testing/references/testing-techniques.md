# Requirements testing techniques and question wording

Documentation and requirements testing is static testing. The techniques
below improve the requirements themselves, not the product.

## Peer review

Used most widely; three forms as complexity and cost grow:

| Form | Who and how | When |
|------|-------------|------|
| Walkthrough | The author shows the work to colleagues for shared understanding and feedback; or authors simply exchange documents for questions | Fastest, cheapest and most frequent |
| Technical review | A team of experts, each representing an area of expertise; the product is not accepted while any reviewer has reservations | Cross-functional requirements |
| Inspection | Structured, systematic, documented review with many specialists | Rare; typically for taking over an unfamiliar project |

## Questions

> In the e2e flow, questions follow the standard in
> `creating-qaravai-testo-tests/before_create_tests.md` («Открытые вопросы:
> стандарт формулировки») — one uncertainty, options with consequences.

If something is unclear or suspicious, ask. Ask customer representatives,
experienced colleagues or refer to background information. A question is useful
only if its answer can improve the requirements.

### Bad questions

- Ask for a vague property without a criterion: “How quickly?” → “very quickly”,
  “as quickly as possible”.
- Shift responsibility without a measurable frame: “What if it’s not fast?”
- Ask about something the requirement already answers: “Always?”.
- Ask without purpose: “Any documents?”.
- Ask “Why?” when the reason is unknown and the answer is “it’s just necessary”.
- Ask “What if the date cannot be selected automatically?” without explaining why
  it cannot be selected.

### Good questions

Ask for a measurable criterion, conditions and consequences:

- “What is the maximum permissible start-up time, on what hardware, with what load,
  with the OS and other applications? Which objectives are influenced by start-up
  speed? May some components load in the background? What is the criterion that
  start-up has finished?”
- “How important is PDF export? How often, by whom and for what purpose is it
  used? Is PDF the only acceptable format? Are external utilities acceptable?”
- “Did you mean the date is generated rather than selected? If so, what algorithm?
  If not, from which set is it selected and how is that set generated?”

### Three more kinds of bad questions

1. The questioner lacks common terminology: “what is a checkbox?”, “how can I
   select several items in a list?”.
2. “What is {something}?” instead of “What do you mean by {something}?” — the
   form asks for a definition instead of a clarification.
3. Asking “what happens if we do it?” about an incorrect or infeasible requirement.

Wording matters: “What is a default date format?” shows incompetence; “What
default date format should be used?” provides useful information. Pulling a
requirement out of context produces questions like “what application do you mean?”

## Test cases and checklists

A good requirement is testable, so there must be objective ways to check it:

- Thinking of checklist items or test cases reveals whether the requirement is
  testable.
- A few ideas do not guarantee quality — it may still conflict with other
  requirements.
- No ideas at all is a red flag.
- Start by ensuring you understand the requirement: read neighbours, ask
  colleagues, postpone and return later.
- At later stages, combine test case development with requirements testing.

## Researching system behavior

Not a single requirement but a whole set: mentally simulate how the user works with
the system built from these requirements and look for ambiguous or undescribed
behavior. Requires experience but finds non-trivial defects invisible when testing
requirements one by one.

## Figures (graphical representation)

Diagrams, mind maps, charts and UML show the whole picture. A DB schema on one
screen can replace dozens of pages of text. Gaps and mismatches become visible.
Generally accepted notations make the schema understandable and modifiable for
colleagues and a good complement to text.

## Prototyping

Often follows a graphical representation and behavior research: sketch interfaces,
evaluate applicability, and turn a successful prototype into a development
template. Dangerous when requirements are unstable and when no rapid prototyping
tools exist.

## Review style (how to deliver findings)

- Do not change the file format or the document layout; use tracked changes and
  comments.
- Do not comment on requirements that are fine.
- Do not repeat the same comment in many places; write once and cross-reference.
- Always anchor a comment to the exact text; quote the fragment if the tool cannot.
- Keep comments short, structured, proofread and polite.
- Explain the problem, not just name it (“ambiguous” says nothing to a non-expert).
- List both sides of an inconsistency and explain its nature.
- Mark any change as a suggestion, never edit requirements silently.
- Match the analysis to the level: no technical details at the business level, no
  general phrases at the product level.
