# Requirements levels and types (incl. constraints)

Use when classifying a requirement before writing findings or tests.

## Levels and types

| Type | Meaning | Examples | Agent check |
|------|---------|----------|-------------|
| Business requirement | Why the product exists: benefit for the customer or the developing company. Output — vision and scope | “A tool showing the best exchange rate in real time”, “2–3× more orders per operator per shift” | Is the goal measurable? Linked to lower-level requirements? |
| User requirement | Tasks the user can perform with the system; formalized as use cases, user stories, scenarios | “On first login the license agreement is displayed”, “Admin sees all current users” | Actor clear? Main/alternate/exception paths stated? |
| Business rule | Domain specifics, constraints and rules adopted by the customer | “A viewed document cannot be edited or deleted”, “Publishing requires editor approval” | Rule explicit? Edge cases and violations defined? |
| Quality attribute | Project-specific non-functional property important for product goals (performance, scalability, recoverability) | “Ready for a new command within one second after cancel” | Measurable? Under what conditions? |
| Functional requirement | System behaviour: what it does and must not do | “Check free disk space during installation”, “Do not dump background documents from RAM within 30 minutes” | Observable behaviour? Inputs/outputs? Error handling? |
| Non-functional requirement | Properties the system must have while implementing behaviour | “MTBF ≥ 100 h with 1000 users”, “Memory never exceeds 2 GB” | Measurable? Load/hardware defined? |
| **Constraint** (limitation) | Limit on the choice of ways and means to build the product | “No Flash”, “800×600…1920×1080 without scrolling”, “Critical functions work without JavaScript” | Stated as a hard limit? Testable? Conflicts with other requirements? |
| External interface requirement | Interaction with other systems and the environment | “AJAX in JSON”, “Logging to the OS event log”, “RFC3207 SMTP over TLS” | Protocol, format, error behaviour defined? |
| Data requirement | Data structures and the data itself, DB usage | “MySQL for system data, MongoDB for user documents”, “Monthly archival transfer” | Format, types, ranges, defaults, uniqueness, retention defined? |

`SRS` (software requirements specification) summarizes all product-level
requirements and can be hundreds or thousands of pages. It appears under many
names: business requirements document, functional spec, requirements document.

Constraints are still requirements: they must be **verifiable**. Soft wishes
(“prefer modern stack”) are not constraints until they become enforceable
criteria.

## How to review constraints

1. List every constraint separately (do not bury it inside a feature story).
2. Ask: can a test or a review prove compliance?
3. Check conflicts (e.g. “must support IE11” vs “use only modern CSS APIs”).
4. Map each constraint to at least one check (compatibility, non-functional test,
   config review).
5. If missing, ask whether platform, compliance or operational limits exist but
   were never written.

## Where requirements come from (gathering techniques)

| Technique | Essence | Watch out |
|-----------|---------|-----------|
| Interview | Specialist talks to a customer representative or expert | Two key players; correspondence also counts |
| Focus groups | Extended interview with a group of the target audience | Group dynamics may hide individual needs |
| Questioning | Questionnaires to many respondents | Bad design gives zero result at high cost |
| Meetings and brainstorming | Rapid exchange of ideas, often combined with other techniques | Needs facilitation to produce decisions |
| Observation | Watching real processes, optionally as a participant | Time-consuming; shows only part of the processes |
| Prototyping | Demonstrate and discuss intermediate product versions | Costs explode with early prototypes and no rapid tools |
| Documentation analysis | Study regulations and existing documents | Works when experts are unavailable |
| Modeling | Model business or technical processes and interactions | Requires a highly skilled analyst |
| Self-(re)writing | Formalize collected information into requirements | You cannot invent requirements for the customer |

Business analysts often come from testing. Useful reading: “Business Analysis
Techniques. 72 Essential Tools for Success” (Cadle, Paul, Turner), “Business
Analysis” (Paul, Yeates, Cadle).

## Agent rules

- Do not invent constraints, business rules or ranges. Assumptions are allowed
  only from the «Допущения по умолчанию» list in
  `creating-qaravai-testo-tests/before_create_tests.md` (price `> 0`, dates `T+N`);
  otherwise write «нет информации» and an open question `Q-N`.
- Prefer “Constraint: …” wording in findings so they are not mistaken for optional
  nice-to-haves.
- Hand conflicting constraint vs feature pairs back to the author before designing
  a large suite.
- Check that technical detail matches the level: business requirements stay
  general, product requirements are detailed and structured.
