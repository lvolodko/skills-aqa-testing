# Automation limits — advantages, disadvantages, efficiency, ROI

Use this when deciding **whether** to automate, not only **how**.

## Advantages

- **Speed.** Execution can exceed human capabilities by orders of magnitude: 36
  smoke checks in a batch script run in under five seconds.
- **No human factor.** No fatigue, inattention or guaranteed character-by-character
  comparison errors.
- **Beyond human capabilities.** Performance testing, high-precision checks and
  operations repeated thousands of times without a single miss.
- **Data handling.** Collecting, storing, aggregating and presenting tens of
  gigabytes of logs and results as neat reports, graphs and tables.
- **Low-level actions.** Working with the application, OS and data channels,
  including emulating resource shortages and recording the reaction.
- **Coverage growth.** Executing cases that were not thought of before, repeating
  them with many data sets, freeing time for new cases.

## Disadvantages and risks

- **Highly skilled personnel.** Automation is a “project within a project” with its
  own requirements, plans and code; the qualification bar is higher than for
  manual testing.
- **Long development and support.** Infrastructure plus cases take a long time.
  With major requirement changes, technology shifts or interface redesigns,
  many cases become outdated and are redone from scratch.
- **Planning and risk management.** Without them the project can be seriously
  damaged; wrong tool choices force redoing the work and buying new tools.
- **Cost of tools.** Commercial tools are tangibly expensive; free analogues do
  not always solve the tasks.
- **Tool diversity.** Thousands of tools complicate strategy, planning, training
  and hiring.
- **Flakiness.** Unstable suites erode trust and hide real defects.
- **Weak oracle.** “Looks fine” expectations cannot be automated well.

## ROI and payback

Factors to evaluate (the essence of the known ROI approaches):

1. Time for manual execution and analysis vs automated execution and analysis.
2. Number of repetitions of the same cases.
3. Time to debug, update and support automated cases — the most difficult and
   dangerous parameter; involve the most experienced people.
4. Availability and workload of specialists — they cannot do other tasks in
   parallel.

Benefit ratio:

```text
A = (N · T_manual) / (N · T_run_and_analyse + T_development_and_support)

A — benefit ratio
N — planned number of builds
T_manual — manual development, execution and analysis per build
T_run_and_analyse — automated execution and analysis per build
T_development_and_support — automated development and support, once
```

Example: `T_manual = 30 h`, `T_run_and_analyse = 5 h`,
`T_development_and_support = 300 h`. The break-even point is the 12th build;
benefit starts from the 13th.

```text
A(1)  = 30 / (5 + 300)   = 0.10
A(12) = 360 / (60 + 300) = 1.00
A(15) = 450 / (75 + 300) = 1.20
```

## High-efficiency situations

| Case / task | What problem automation solves |
|-------------|--------------------------------|
| Regression testing | The number of cases grows with each build; their point is to confirm that working functionality still works |
| Installation testing, environment setup | Repetitive routine: installer, file locations, config files, registry entries |
| Configuration and compatibility testing | The same cases on many platforms, settings and input sets |
| Combinatorial techniques (domain testing) | Generate combinations instead of enumerating them by hand (e.g. 100 parameters and 100 values each) |
| Unit testing | Thousands of atomic checks with no room for error |
| Integration testing | Interaction of components below the UI level |
| Security testing | Many checks per run where nothing can be missed |
| Performance testing | Load intensity and parameter collection beyond human ability |
| Smoke testing of large systems | Many simple, automatable cases on each build |
| Applications without a GUI | Services, servers, libraries, console tools |
| Long routine operations | Large data comparisons, high precision, many files, long execution |

## Low-efficiency situations

| Case / task | Why automation does not help |
|-------------|------------------------------|
| Planning, case development, defect reports, result analysis | The computer does not think |
| Functionality tested a few times | The cost does not pay off |
| Low tool abstraction | Too much complicated code, errors in the cases themselves |
| Poor logging and data collection | You get “something is broken somewhere”, no diagnosis |
| Unstable requirements | Much has to be redone; automation is more expensive than manual |
| Complex combinations of many technologies | High complexity, low reliability, hard estimation |
| Planning or manual testing problems | Automation of chaos produces automated chaos |
| Time constraints, missed deadlines | Automation only consumes resources at first |
| Usability and accessibility | Human evaluation is faster, cheaper and more reliable |

## Decision checklist

- [ ] Repeated enough to pay back maintenance?
- [ ] Expected result machine-checkable?
- [ ] Interface stable enough (API preferred over brittle UI)?
- [ ] Owner for failures and upkeep named?
- [ ] Specialists available and not overloaded?
- [ ] Break-even point (builds) acceptable for the project?
- [ ] If the deadline is tight — is manual coverage the safer default for now?

**Agent rule:** better to test something manually than to ship empty or unfinished
automation when time constraints kill setup and maintenance.
