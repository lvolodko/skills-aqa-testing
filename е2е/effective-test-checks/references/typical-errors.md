# Typical mistakes in checklists, test cases, and suites

1. **Vague expected result** — “works correctly”, “OK”, “as designed” with no observable check.
2. **Missing preconditions** — case depends on data/state that is not stated.
3. **Multiple objectives in one case** — hard to maintain and diagnose.
4. **Unnumbered or compound steps** — several actions in one step; unclear where it failed.
5. **Duplicate equivalence class** — many values that test the same behavior.
6. **Boundaries skipped** — only mid-range values for min/max fields.
7. **Checklist used as full regression** — no priority, no traceability, false sense of coverage.
8. **Giant suite without purpose** — smoke, sanity, and deep regression mixed.
9. **UI-only wording for API rules** — expected result ignores contract/status/body.
10. **No negative cases** for validation-heavy inputs.
11. **Copy-paste cases** with tiny wording changes and same oracle.
12. **Unstable data** — depends on leftover prod-like state without cleanup/setup.
13. **Implementation detail as requirement** — case asserts internal code paths without oracle from spec.
14. **Missing link to requirement / risk** — cannot explain why the case exists.
15. **All combinations listed** for independent flags without pairwise or risk filter.
16. **Title in implementation jargon** — API/DB field names or code slang (`applied_promos`, soft-delete, `is_active=true`) instead of service business terms from proto/UI/glossary.

## Agent rules

- Reject or rewrite cases that fail items 1–4 before expanding the suite.
- Prefer fewer strong cases over many weak duplicates.
- Rewrite titles that use field/implementation names so they use service business terms.
