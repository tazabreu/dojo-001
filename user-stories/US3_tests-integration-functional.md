# US3 — Automate integration & functional tests

## User story

As a data quality owner, I want automated tests validating the pipeline end-to-end against business rules and acceptance criteria, so that changes can be verified quickly and reliably beyond unit tests.

## Scope

Write automated tests that:

- run locally
- execute the pipeline on a known fixture dataset
- assert resulting SQLite contents and invariants

---

## Minimum test layers expected

### Layer 1 — Integration test (end-to-end)

- Run pipeline on a fixture CSV
- Assert produced SQLite database matches expected invariants

### Layer 2 — Functional tests (business rules)

Verify the business rules are satisfied, not just individual functions.

Unit tests are welcome but not sufficient on their own for this story.

---

## Test requirements (mapped to business rules)

### TR1 — Dedupe correctness

Fixture must include:

- multiple rows for same `(symbol, timestamp)` with different “quality”

Test must assert:

- exactly one output row for that key
- the chosen row aligns with the documented tie-breaker

### TR2 — Price normalization

Fixture must include price variants:

- `"101.2"`
- `"101.20"`
- `"101,20"`

Test must assert:

- stored value is numeric
- numeric equality matches expected value

### TR3 — Timestamp normalization to UTC

Fixture must include:

- timestamp with explicit offset
- timestamp without offset (assume America/New_York)

Test must assert:

- stored `ts_utc` equals expected UTC instant(s)

### TR4 — Quarantine invalid rows

Fixture must include invalid rows:

- missing symbol
- missing timestamp
- missing/unparseable price

Test must assert:

- invalid rows are not loaded into facts
- invalid rows exist in quarantine with correct error code/reason

### TR5 — Idempotency

Test must:

- run the pipeline twice on the same fixture
- assert no growth in target tables on second run

### TR6 — Schema constraints and indexes

Test must assert:

- uniqueness constraint exists to prevent duplicates
- key indexes exist

For SQLite, acceptable ways include:

- `PRAGMA index_list(table_name)`
- `PRAGMA index_info(index_name)`
- checking schema DDL in `sqlite_master`

---

## Acceptance criteria

### AC1 — One command runs tests locally

A single command runs your full test suite (tooling is your choice).

### AC2 — Tests validate business rules end-to-end

Tests demonstrate correctness of:

- dedupe
- typing
- time normalization
- quarantine
- idempotency

### AC3 — Tests are deterministic

Tests produce consistent outcomes across runs and machines.

### AC4 — Tests provide actionable failures

When a test fails, it is clear which rule was violated and why.

---

## Suggested demo evidence

- Show one meaningful end-to-end test (or test suite run)
- Highlight one test that validates a business rule beyond unit tests
- If time: show idempotency test outcome (counts unchanged after second run)
