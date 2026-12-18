# Good requirements properties — typical problems, detection, fixing

Use this checklist per requirement. Each property below lists its typical
problems, how to detect them and how to fix them.

## Completeness

The requirement is complete and final: it provides all necessary information,
nothing is omitted as “obvious to everyone”.

Typical problems:

- No non-functional requirements or references to them (e.g. “passwords must be
  encrypted” — with which algorithm?).
- Only part of an enumeration is given (“export to PDF, PNG, etc.” — what is
  “etc.”?).
- Ambiguous references (“see above” instead of “see section 123.45.b”).

Detect: ask questions, draw a graphical representation, rely on subject knowledge.
Fix: retrieve and add the missing information; revise the requirement.

## Atomicity

A requirement is atomic if it cannot be split without losing completeness and
describes exactly one situation.

Typical problems:

- One requirement contains several independent requirements (“the ‘Restart’ button
  must not be displayed when the service is stopped, the ‘Log’ window must contain
  at least 20 records”).
- Variation is hidden in grammar (“if the user confirms and edits or postpones the
  order…” — three cases).
- Several independent situations are combined (“on login a greeting; after login
  the username; on logout a farewell”).

Detect: think and discuss; an overloaded section probably needs decomposition.
Fix: rework and restructure into sections, paragraphs and sub-paragraphs.

## Consistency

No internal inconsistency and no conflicts with other requirements or documents.

Typical problems:

- Contradiction inside one requirement (“after successful login of a user without
  login rights…”).
- Contradictions between requirements, table and text, figure and text,
  requirement and prototype (“712.a: the button is always red”; “36452.x: the
  button is always blue”).
- Wrong or different terminology for the same object (“window resolution” instead
  of “screen resolution”).

Detect: memory helps, but a graphical representation of the system is
indispensable.
Fix: clarify with the customer and change the requirements.

## Unambiguousness

Only one objective interpretation; no slang, non-obvious acronyms or vague words.

Typical problems:

- Subjective terms: adequate, be able to, easy, provide for, as a minimum, be
  capable of, effectively, timely, as applicable, if possible, TBD, as appropriate,
  if practical, but not limited to, normal, minimize, maximize, optimize, rapid,
  user-friendly, simple, often, usual, large, flexible, robust, state-of-the-art,
  improved, efficient.
- Undeciphered acronyms: does “FS” mean file system, file searcher or fixation
  service?
- “Obvious to everyone” assumptions (where file names come from; how a multipage
  PDF is split into page-1, page-2…).

Detect: search for the indicator words; try to think of objective checks (it is
hard to check an ambiguous requirement).
Fix: numbers and formulas first; otherwise precise technical terms and references
to standards.

## Feasibility

Technologically feasible within budget, timeline and staff.

Typical problems:

- “Gold plating”: long, expensive and practically useless features (“database
  connection settings support gesture recognition from a 3D input device”).
- Technically infeasible at the current level (“AI makes an unambiguous and
  correct judgement on contract benefit”).
- Fundamentally unrealistic (“the search engine predicts all search options and
  caches their results”).

Detect: only through experience and knowledge of development and the domain.
Fix: discuss with the customer, change or remove the requirement, or revise project
terms.

## Obligatoriness and up-to-date state

If a requirement is not mandatory, exclude it; if it is necessary but not very
important, rank it. Obsolete requirements must be removed or revised.

Typical problems:

- Requirements added “just in case”.
- Incorrect ranking by importance or priority.
- Obsolete requirements left in place.

Detect: periodic review, preferably with the customer.
Fix: redraft — remove irrelevant parts, re-rank and reword changed priorities.

## Traceability

Vertical traceability links requirements of different levels; horizontal links a
requirement to the test plan, test cases, architecture, code. Tools: requirements
management systems, traceability matrices.

Typical problems:

- No numbering, structure, table of contents or working cross-references.
- No requirements management tooling.
- The set is incomplete, sketchy, with obvious gaps.

Detect: unanswered questions “where did this requirement come from?”, “where are
the related requirements?”, “what does it affect?”.
Fix: rework the structure and add cross-references to allow fast navigation.

## Modifiability

Ease of changing a requirement or a set without violating the other properties.

Typical problems:

- Non-atomic and non-traceable requirements: changes produce inconsistency.
- Initially inconsistent requirements: any change worsens the situation.
- Inconvenient form (dozens of huge text documents, no tooling).

Detect: if a change leads to lost traceability, modifiability is impaired; almost
any other property violation also hurts modifiability.
Fix: rework with traceability as the primary goal; fix other problems meanwhile.

## Ranked for importance, stability, priority

- **Importance** — how much project success depends on implementing it.
- **Stability** — likelihood that it will not change in the foreseeable future.
- **Priority** — the order and timing of team effort.

Typical problems and consequences:

- No ranking or wrong ranking.
- Importance errors misallocate effort toward secondary tasks and can fail the
  project.
- Stability errors cause pointless work on requirements that will change.
- Priority errors disrupt the customer's desired implementation sequence.

Detect: periodic review with the customer.
Fix: adjust the values while reworking the requirements with the customer.

## Correctness and verifiability

Derived from all the properties above: if at least one is violated, correctness and
verifiability are violated. Verifiability means objective test cases exist that
show the requirement is implemented correctly.

Typical problems:

- Misprints, especially in acronyms (a meaningful acronym turns into another
  meaningful but irrelevant one).
- Unjustified design and architectural requirements.
- Poor layout, graphics, grammar and punctuation.
- Wrong detail level (too detailed at the business level, too shallow at the
  product level).
- Requirements for the user, not the application (“the user must be able to send
  a message”).

Detect: as an integral property, via all previous techniques.
Fix: from fixing a typo to a global redesign of the requirement set.

Useful short guide: “Writing Good Requirements — The Big Ten Rules” (Tyner Blain).
