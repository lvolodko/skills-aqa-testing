# 10. Sample data for pairwise testing

Example domain: configure a report export.

## Parameters and values

| Parameter | Values |
|-----------|--------|
| Format | `CSV`, `XLSX`, `PDF` |
| Locale | `en`, `ru` |
| Compression | `none`, `zip` |
| Email delivery | `yes`, `no` |

Full combinatorial size: `3 × 2 × 2 × 2 = 24`.  
Pairwise goal: every pair of values across parameters appears in at least one row (impossible pairs excluded first — none here).

## Example pairwise suite (9 rows)

This is a teaching sample, not a claim of a unique optimal array.

| # | Format | Locale | Compression | Email delivery |
|---|--------|--------|-------------|----------------|
| 1 | CSV | en | none | yes |
| 2 | CSV | ru | zip | no |
| 3 | XLSX | en | zip | yes |
| 4 | XLSX | ru | none | no |
| 5 | PDF | en | none | no |
| 6 | PDF | ru | zip | yes |
| 7 | CSV | en | zip | no |
| 8 | XLSX | en | none | yes |
| 9 | PDF | ru | none | yes |

## How to use

1. List independent parameters and discrete values.
2. Remove impossible combinations (business constraints).
3. Build or generate a pairwise set; start from a table like above for small demos.
4. Turn each row into a test case with the same shared steps and row-specific data.
5. Add extra rows only for high-risk triples the pairwise set misses.

## Limits

- Pairwise targets **pair coverage**, not all triples/N-wise interactions and not exhaustive testing.
- Bugs that appear only on a specific 3+ value interaction may be missed unless you add risk-based extra rows.
- Dependent parameters (value of A forbids value of B) must be constrained first; otherwise the suite includes impossible cases or misses real ones.
- Pairwise does not replace EP/BVA inside a single ranged field — combine techniques when needed.
- Under time constraints, prefer a smaller pairwise set plus critical triples over an unfinished full combinatorial matrix.

## Agent rules

- Do not expand to all 24 unless the user explicitly requires exhaustive combinations.
- State that pairwise targets **pair coverage**, not full N-wise coverage.
- If a tool (PICT, allpairs, etc.) is available, generate from the parameter table; otherwise use a compact manual table.
