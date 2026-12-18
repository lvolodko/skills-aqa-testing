# Notes: test cases for automation

An automated case is closer to a miniature set of requirements for a small program
than to a human-readable description of correct behaviour. The computer cannot
work with “intuitive descriptions”.

## Ready-for-automation checklist

- [ ] Stable expected result (contract, status, field, DB row)
- [ ] Expected result described precisely: titles, fields, elements, exact values
- [ ] Expected result does not depend on an open question `Q-N` of any priority
      (stop rule, «стоп-кран»: [before_create_tests.md](../../creating-qaravai-testo-tests/before_create_tests.md),
      item 4 of «Единый поток»); such a case is not automated until the question is closed
- [ ] Deterministic preconditions (data created in test, cleanup defined)
- [ ] No “visually verify” / “make sure it’s convenient” steps
- [ ] Unique title and clear failure message intent
- [ ] Independent of other cases’ execution order (or an explicit dependency is documented)
- [ ] Environment assumptions listed (flags, users, migrations)
- [ ] Timing: condition waits instead of fixed sleeps
- [ ] Idempotent re-run on the same environment
- [ ] No tool-specific or platform-specific commands in the case
- [ ] No hardcoded values that a specialist would have to replace

## Specifics of automated cases (bad → good)

**Expected result** — explicit and checkable.

- Bad: `The standard search page loads.`
- Good: `The search page loads: title = “Search page”, form with input type=text and
  input type=submit value=“Go!”, logo “logo.jpg”, no other images.`

**Tool-agnostic wording.**

- Bad: `1. Click the “Search” link. 2. Use clickAndWait to synchronize the timing.`
- Good: `1. Click the “Search” link. 2. Wait for the page to load.`

**Platform-agnostic wording.**

- Bad: `Send the application a WM_CLICK message in any visible window.`
- Good: `Pass focus to any non-minimized application window (maximize one if none).
  Emulate a left mouse button click for the active window.`

**Explicit timing.**

- Bad: `1. Click the “Expand data” link. 2. Select “Unknown” from the list appeared.`
- Good: `1. Click the “Expand data” link. 2. Wait until the “Extended data” list
  (id=extended_data) becomes enabled. 3. Select “Unknown” from it.`

**No hardcoding.**

- Bad: `Open http://application/.`
- Good: `Open the application main page.`

**Universal interaction.**

- Bad: `Send WM_KEY_DOWN, {character}, WM_KEY_UP to the “Search” field.`
- Good: `Emulate typing the value into the “Search” field from the keyboard
  (pasting or direct assignment is not suitable).`

**Independence.**

- Bad: `From the file created by the previous test …`
- Good: `Set the “Use stream buffer file” checkbox. Activate data transfer.
  Read from the buffer file …`

**Programming practices.**

- Bad: `if ($date_value == '2015.06.18')` — hardcoding, magic value.
- Good: `if ($date_value == date('Y.m.d'))` — meaningful data constant.
- Also avoid `if ($status = 42)` (assignment instead of comparison); put constants
  on the left: `if (POWER_USER == $status)`.

## False positives — the worst failure mode

A false positive case passes while the application is broken, giving the team
false confidence and hiding defects. Causes: wrong tool command chosen (e.g.
`verifyEditable` instead of `verifyChecked` for a checkbox), weak assertions
(“response not empty”), check replaced by an action.

A separate gross mistake: replacing a check with an action or vice versa — verifying
a field value must not change it; a check must not toggle a checkbox.

## Data for automated cases

| Source | Examples |
|--------|----------|
| Random values | random numbers, symbols, elements from a set |
| Algorithmic generation | numbers in a range, strings of random length from a character set, files growing by a rule (10 KB, 100 KB, 1000 KB) |
| External sources | database, web service |
| Collected working data | documents and files produced by real users |
| Manual generation | 10–100 e-mail addresses by hand faster than writing a generator |

## Anti-patterns

1. UI E2E for pure validation math already covered by unit/API tests.
2. Shared dirty data between parallel tests.
3. Catch-all asserts that hide regressions.
4. Sleep-based synchronisation instead of waiting for a state.
5. Hard-coded production IDs that vanish or conflict.
6. One mega-test that walks the whole product.
7. Silent retries that mask real defects.
8. Manual leftover steps inside an “automated” case without an automated oracle.

## Rewrite pattern

Manual:

1. Open the form
2. Enter a normal age
3. Ensure everything is fine

Automated-oriented:

1. Arrange: create user session / API client; prepare payload `age=30`
2. Act: call the endpoint or submit the form via a stable control
3. Assert: status `200` and body field `accepted=true` (or UI element text equals expected)

## Flaky triage (short)

- Intermittent fail → check data races, environment, waits, parallel isolation.
- Always fail → treat as a product or assertion defect, not “flake”.
