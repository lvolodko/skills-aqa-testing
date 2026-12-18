# 7. Examples of using testing techniques

Minimal worked examples. Adapt field names to the product under test.

## Equivalence partitioning (EP)

Rule: age must be an integer from 18 to 65 inclusive.

| Partition | Example | Expected |
|-----------|---------|----------|
| Valid | 30 | Accepted |
| Invalid low | 17 | Rejected |
| Invalid high | 66 | Rejected |
| Invalid type | `"x"` / empty | Rejected |

## Boundary value analysis (BVA)

Same rule `[18, 65]`. Prefer: `17, 18, 19, 64, 65, 66` (+ one valid mid if not already covered).

## Decision table

Access: allow only if `authorized = Y` and `has_permission = Y`.

| Condition | R1 | R2 | R3 | R4 |
|-----------|----|----|----|-----|
| Authorized | Y | Y | N | N |
| Has permission | Y | N | Y | N |
| **Allow access** | Y | N | N | N |

One case per rule column.

## State transition

Import statuses: `NEW → PROCESSING → SUCCESS` or `NEW → PROCESSING → VALIDATION_ERROR`.

Cases:

1. Valid path to `SUCCESS`
2. Valid path to `VALIDATION_ERROR`
3. Illegal transition (e.g. `SUCCESS → NEW`) → rejected / ignored per spec
4. Terminal state has no unexpected further transitions

## Use case / scenario

Checkout:

1. Main path: cart → payment OK → order created
2. Alternate: payment retry then success
3. Exception: payment declined → order not created, clear error

## Pairwise (see sample data file)

When 3+ independent parameters with 2+ values each would explode combinations, cover each pair of values at least once. Full sample: [pairwise-sample-data.md](pairwise-sample-data.md).

**Limit:** pairwise ≈ pair coverage only — not full interaction coverage; add risk-based cases for critical triples the pairwise set may miss.

## Choosing a technique

| Signal | Technique |
|--------|-----------|
| Ranges, lengths, counts | EP + BVA |
| Combined business rules | Decision table |
| Status lifecycle | State transition |
| End-to-end user goal | Use case |
| Many independent options | Pairwise |
| Broad shallow pass | Checklist |
