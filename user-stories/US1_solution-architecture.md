# US1 — Define the solution architecture

## User story

As a data platform team, we want a clear, local, reproducible architecture to ingest an imperfect intraday market data CSV into a query-friendly SQLite dataset, so that the solution is implementable quickly, understandable by others, and testable end-to-end.

## Scope

Architecture and design only:

- the pipeline stages and responsibilities
- the data model and constraints
- the operational behaviors (idempotency, error handling, observability)
- the interface (how it’s run/configured locally)

Implementation is covered in US2.

---

## Constraints and assumptions

- Everything runs locally
- Input and output are local files:
  - **CSV input file**
  - **SQLite output file**
- No external systems (no cloud services, no managed databases)
- Assume timestamps without explicit offset are in **America/New_York**
- Quality improvements must be deterministic and testable

---

## What you must produce

A short architecture write-up (recommended: README section or a short doc) that includes:

1. **Pipeline stages (and boundaries)**
   - ingest
   - validate
   - cleanse
   - normalize
   - load
   - verify

2. **Target schema**
   - tables, keys, constraints, indexes
   - why the model supports key queries

3. **Idempotency strategy**
   - running the pipeline twice should not duplicate output data

4. **Error handling**
   - what constitutes a hard failure vs a quarantined row

5. **Observability**
   - minimal metrics and logs sufficient for debugging and demo:
     - rows read
     - rows loaded
     - rows deduped
     - rows quarantined

6. **Example queries**
   - provide 2–3 SQL queries enabled by the target model

---

## Functional requirements

### FR1 — Stage responsibilities

Define responsibilities and inputs/outputs for each stage:

- Ingest: read CSV rows + capture raw details (line numbers if possible)
- Validate: required fields and basic shape checks
- Cleanse: apply formatting/typing cleanup
- Normalize: canonicalize symbols, timestamps, and related fields
- Load: write into SQLite with constraints and idempotency
- Verify: confirm row counts and invariants for the run

### FR2 — Data contract

Define required vs optional fields and how missing/invalid values are treated.

### FR3 — Schema quality

Define schema that enables efficient querying and prevents double-inserts:

- unique key preventing duplicates per symbol and timestamp
- typed columns suitable for numeric and time filtering
- indexes aligned to expected query patterns

### FR4 — Idempotent run design

Specify a strategy, such as:

- unique constraints + upserts
- deterministic row hashing and conflict resolution
- run metadata in an ingest_run table

### FR5 — Quarantine strategy

Define a place and format for invalid rows, including:

- original row reference (line number or surrogate)
- error code/reason
- raw row material (string or JSON)

### FR6 — Config

Define how to provide:

- input CSV path
- output SQLite path

---

## Acceptance criteria

### AC1 — Deliverable completeness

Architecture write-up includes:

- stage-by-stage responsibilities
- data contract
- schema definition (DDL preferred)
- idempotency strategy
- error handling/quarantine rules
- observability summary metrics
- example SQL queries

### AC2 — Diagram-as-code (recommended)

Include a diagram-as-code using **Mermaid** or **PlantUML**.

If helpful, produce a **C4-style** diagram (Container-level is sufficient). Example acceptable patterns:

- “System Context” (who uses pipeline)
- “C4 at Container level” (CLI/runner, transformer, SQLite store, quarantine store)

### AC3 — Query support

The proposed schema clearly supports at least:

- latest price per symbol
- time-range query for a symbol
- aggregation by time bucket (hourly), or a clear statement of how it would be done

### AC4 — Deterministic behavior

Design choices ensure deterministic outcomes (especially dedupe and idempotency), enabling reliable test automation in US3.

---

## Notes / hints

### Suggested schema pattern (non-prescriptive)

A normalized layout tends to work well:

- `instrument` dimension (unique symbol)
- `intraday_price` fact table with `(instrument_id, ts_utc)` uniqueness
- `ingest_run` for run-level metrics (optional but useful)
- `row_quarantine` for invalid input rows

Alternative schemas are acceptable if they meet the acceptance criteria.

### Dedupe rule (must be documented)

Define one deterministic record per `(symbol, timestamp)` and document tie-breakers. Example tie-breakers:

- prefer rows with non-null volume
- if tied, prefer higher precision price or latest occurrence (choose one)

---

## Suggested evidence for demo

- A diagram (Mermaid/PlantUML)
- Schema DDL (in the doc)
- 2–3 SQL queries written against the proposed tables
