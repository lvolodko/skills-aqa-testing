# Test automation technologies

High-level technologies from the automation chapter. “Old” solutions are still
used, either as components of newer ones or independently.

## Evolution and hierarchy

```text
Behaviour-driven testing (BDT)
  └─ Data- and keyword-driven combination
       └─ Keyword-driven testing (KDT)
            └─ Data-driven testing (DDT)
                 └─ Record and playback
                      └─ Frameworks
                           └─ Particular solutions
```

Each technology grew out of the previous one: data outside the case, then
behaviour outside the case, then reusable abstractions.

## Particular solutions

A small program for one unique task, in any high-level language, batch file or OS
script. Typical tasks: prepare a database with a million users, build a directory
tree with files, restart a set of servers and bring them to a required state.

| Advantages | Disadvantages |
|------------|---------------|
| Quick and easy, effect is immediate | No universality, reuse is hard |
| Any tool the tester knows | Fragmented and inconsistent solutions |
| Can find effective solutions when basic tools fail | Nobody except the author understands it |
| Good for prototypes before heavyweight solutions | Sign of “artisanal production” |

## Data-driven testing (DDT)

Input data and expected results are moved outside the case: CSV, XLSX, database,
or generation during the run. The case code does not change when data changes.

Typical uses: authentication on many username/password pairs, filling forms with
different data, running combinatorial data sets.

| Advantages | Disadvantages |
|------------|---------------|
| No redundancy in case code | Case logic still hard-coded; logic changes need rewriting |
| Human-readable data format | Poor format choice kills readability |
| Coding-free colleagues can prepare data | Needs data generation tools |
| Same data set for different cases and platforms | Complex heterogeneous data makes code complex |
| Data reusable for new tasks | Shared data may be modified for other cases |
| | Weak data collection on failure |

## Keyword-driven testing (KDT)

Commands (behaviour specification) are moved outside the case as keywords:
`moved`, `intact`, `equals`. Selenium IDE is a classic example: action + optional
parameter 1 + optional parameter 2.

The turning point that involved non-technical specialists: filling CSV/XLSX is
enough. The same keyword sets can be processed by different tools and languages.

| Advantages | Disadvantages |
|------------|---------------|
| Maximum removal of redundancy | Complex and long development |
| Mini-frameworks for a wide task range | High probability of errors |
| Higher abstraction, adaptable to other tools | Low-level operations may be impossible |
| Human-readable data and commands | Effect is not immediate |
| Non-programmers can describe logic | Requires highly qualified staff and keyword training |
| Reusable and extendable | |

## Frameworks

Ready-made, popular solutions combining DDT, KDT and particular solutions at a
high abstraction level. Common properties: high abstraction while still allowing
low-level actions, universality, quality of popular frameworks.

Families: xUnit (unit), Selenium (web), mobile, performance. Free and paid,
libraries and GUI applications, narrow and broad.

| Advantages | Disadvantages |
|------------|---------------|
| Widespread, versatile | Time to learn |
| Good docs and community | Own framework = a new software project |
| High abstraction | Migration is hard |
| Many ready solutions and best practices | Support may be discontinued |
| | High risk of choosing the wrong framework |

## Record and playback

1. Tester performs the case manually; the tool records actions.
2. The recording becomes code in a high-level or tool-specific language.
3. Tester edits the code.
4. The code runs automatically.

Good for training beginners; macros in office applications use the same idea.

| Advantages | Disadvantages |
|------------|---------------|
| Extremely easy to learn | Linear cases: no loops, conditions, functions |
| Fast “case skeleton” | Records unnecessary actions |
| Collects locators, labels, names automatically | Hardcoding; moving to DDT requires rework |
| Automates routine clicks and typing | Bad names, formatting, no comments |
| Usable without programming skills | Low reliability: no error or condition handling |

It is not a universal tool and cannot replace manual work on case code, but it
accelerates simple routine tasks.

## Behaviour-driven testing (BDT)

Focuses on overall application actions in typical user tasks instead of technical
details. Formula **given–when–then**:

- **Given** — the initial situation of the user.
- **When** — the user's actions in that situation.
- **Then** — the expected application behaviour.

Example:

- Given the application is running.
- When I place a file of a supported size and format in the input directory.
- Then the file is moved to the output directory and its text is converted to UTF-8.

Tools: Behat, JBehave, NBehave, Cucumber.

| Advantages | Disadvantages |
|------------|---------------|
| Focus on end-user needs | High-level cases miss many defects |
| Simplifies cooperation of specialists | Information may be insufficient for direct automation |
| Easy and fast case creation and analysis | Should be supplemented by lower-level cases |

TDD (red-green-refactor), BDD development, unit testing and similar are on the
border of testing and development and are out of scope here.

## Functional decomposition

Functional decomposition is the process of determining functions by dividing a
function into several low-level subfunctions. It underlies almost any automation
technology: reusable low-level actions (find field, fill field, find button, click
button, compare label) let you solve high-level tasks (authorization, ordering)
without reimplementing the lowest level.

```text
Authorization
  ├─ Input username   → find field, fill field
  ├─ Input password   → find field, fill field
  ├─ Send data        → find button, click button
  └─ Check result     → find label, compare label
```

## Automation beyond testing tasks

The same principles apply to the rest of a tester's work:

- **Batch files** for sequences of operations, from copying files to deploying a
  test environment; launching an application with all parameters prepared.
- **Data generation and layout** with office applications, databases and small
  programs — instead of manually numbering 300 table rows.
- **Report preparation**: a script that produces tables and graphs instead of
  hours of scrolling through logs.
- **Workplace management**: backups, updates, disk cleanup — the computer should
  do it itself.
- **Mail sorting and processing**: rules in the mail client save hours per year.
- **Virtualization**: preconfigured machines and snapshots instead of reinstalling
  software every time.
