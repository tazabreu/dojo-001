# US2 — Implement the pipeline

## User story

As an analyst, I want intraday market data from a local CSV loaded into a SQLite database with improved quality and a query-friendly schema, so that I can run intraday analytics reliably using SQL.

## Scope

Implement an end-to-end pipeline that:

- reads a local CSV file
- performs deterministic quality improvements
- loads a SQLite file with constraints and indexes
- emits a run summary

The implemented architecture should follow the artifacts produced by US1

---

## Business rules (must be implemented)

### BR1 — Symbol normalization

- Trim whitespace
- Uppercase symbols
- Optionally normalize known oddities (document if you do)

### BR2 — Timestamp standardization

- Convert input timestamps to **UTC** and store as `ts_utc`
- If an input timestamp has no offset/timezone, assume **America/New_York**

### BR3 — Numeric typing (price)

- `price` must be stored as numeric (not string)
- Accept common messy variants:
  - `"101.2"`, `"101.20"`, `101.2`
  - `"101,20"` (comma decimal)

### BR4 — Numeric typing (volume)

- Store as integer or NULL when invalid/missing
- Define what constitutes invalid volume (empty, non-numeric, negative)

### BR5 — Quarantine invalid rows

Rows must be quarantined (not loaded) when required fields are missing/invalid:

- missing symbol
- missing or unparseable timestamp
- missing or unparseable price

Quarantine entries must include:

- row reference (line number or equivalent)
- raw row content
- error code + message

### BR6 — Deterministic deduplication

Final dataset must contain exactly one record per `(symbol, ts_utc)`.

Tie-breaker must be deterministic and documented. Example:

1. prefer non-null volume
2. if tied, prefer higher precision price
3. if still tied, prefer latest occurrence in file

### BR7 — Idempotency

Re-running the pipeline with the same input must not create duplicates or “grow” the final tables.

---

## Functional requirements

### FR1 — Local execution interface

Provide a simple local execution method:

- a single command or script is enough (e.g., `make run`, `python -m ...`, `npm run ingest`, etc.)

Inputs must be configurable:

- input CSV path
- output SQLite path

### FR2 — Schema creation

Pipeline must create or migrate the SQLite schema before loading data.

Minimum expectations:

- constraints that prevent duplicate fact rows
- indexes aligned with key queries

### FR3 — Load behavior

- Create instruments (symbols) deterministically
- Load intraday facts using your dedupe strategy
- Track and write quarantined rows

### FR4 — Run summary

At the end of execution, emit:

- rows read
- rows loaded
- rows deduped
- rows quarantined

### FR5 — Query enablement

The output database must make the following queries straightforward and efficient:

- latest price per symbol
- time-range query for one symbol

An hourly aggregation / OHLC query is a good stretch goal but not mandatory unless you choose it in your design.

---

## Acceptance criteria

### AC1 — End-to-end pipeline works locally

A team can run a single command and get a SQLite output file.

### AC2 — Constraints enforce core integrity

The schema prevents duplicate final facts:

- unique key on `(symbol, ts_utc)` or `(instrument_id, ts_utc)`
- `price` is non-null in loaded fact rows

### AC3 — Data normalization is visible

A reviewer can verify:

- symbols are uppercased and trimmed
- timestamps are stored as UTC
- prices are numeric
- volume is integer or NULL

### AC4 — Quarantine is functional and inspectable

Invalid rows do not appear in fact tables and do appear in quarantine storage with:

- row reference
- raw row content
- error code

### AC5 — Deterministic dedupe

Duplicate/near-duplicate inputs result in exactly one output record per key, consistently.

### AC6 — Idempotent re-runs

Running the pipeline twice with the same input does not increase row counts in:

- instruments
- facts

### AC7 — Indexes present for key access paths

At minimum, indexes exist for:

- `(instrument_id, ts_utc)` or `(symbol, ts_utc)`
- time slicing / ordering by timestamp

---

## Suggested example SQL queries (for demos)

### Q1 — Latest price per symbol

Demonstrate retrieving the most recent record per symbol.

### Q2 — Time-range query for a symbol

Demonstrate a time-window query using `ts_utc`.

### Q3 — Optional: hourly aggregation (stretch)

Demonstrate bucketing by hour and computing OHLC or average.

---

## Suggested evidence for demo

- Show run summary output
- Show 1–2 SQL queries executed against the SQLite file
- Show quarantine table/records for invalid inputs
