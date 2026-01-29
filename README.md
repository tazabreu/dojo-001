# Dojo: AI-first PDLC immersion (Copilot Agent Mode) — Data pipeline scenario

Continue our immersion on an **AI-first PDLC** by exercising concepts around **GitHub Copilot Agent Mode’s** capabilities, combined with **solution design, coding, and testing**.

The technical scenario is a small, local data pipeline that ingests an imperfect intraday market data CSV and loads it into a query-friendly SQLite database file.

This repository contains **instructions only**.

---

## Quick Links

- User Stories
  - [US1 — Solution architecture](./user-stories/US1_solution-architecture.md)
  - [US2 — Pipeline implementation](./user-stories/US2_pipeline-implementation.md)
  - [US3 — Integration & functional tests](./user-stories/US3_tests-integration-functional.md)
- Starting dataset
  - [data/source.csv](./data/source.csv)
- Facilitator guide
  - Provided separately (not published in this public repo)

---

## Agenda (60 minutes, 10–40–10)

- **10 min** — Intro + instructions
  - AI-first PDLC framing + Agent Mode workflow
- **40 min** — Exercise (team breakouts)
  - Work in your team breakout
  - Coach and Tech Program team will roam to help unblock
- **10 min** — Plenary
  - Team demos + debrief (each team shares outcomes and learnings)

---

## Goals

### 1) Pair on architecture with AI

Use AI (ASTRA or Copilot Agent Mode) to accelerate architecture problem-solving and decision-making for **US1**.

### 2) Get comfortable with Agent Mode delivery

Use Agent Mode to generate the bulk of implementation and test scaffolding for **US2** and **US3**, while you focus on:

- critical thinking
- trade-offs
- correctness
- review and refinement

### 3) Improve quality beyond unit tests

Add integration/functional tests to validate business rules and ensure changes remain safe over time.

---

## Context and data characteristics

You will ingest a **local CSV** containing intraday prices for equities recorded at different times during the day.

The input is intentionally imperfect and may include:

- duplicates and near-duplicates
- symbol casing/whitespace inconsistencies (e.g., `aapl`, ` AAPL `)
- timestamp format variations and optional timezone offsets
  - assume **America/New_York** when no offset is present
- prices represented inconsistently:
  - numeric strings (e.g., `"101.2"`)
  - varying precision (`"101.2"` vs `"101.20"`)
  - comma decimals (e.g., `"101,20"`)
- missing or invalid volume (e.g., empty string, `"N/A"`, `"1_000"`)
- redundant columns (e.g., both a combined timestamp and separate date/time fields)

### What “good” looks like

By the end, you should have a SQLite dataset that is:

- **typed** (timestamps, numerics)
- **normalized** (symbols and schema)
- **deduplicated** deterministically
- **idempotent** (safe re-runs)
- **query-friendly** (indexes + structure that supports common analytics)
- **test-verified** through integration/functional tests

---

## Your decisions (tech stack & architecture)

This is a timeboxed exercise. You decide what makes sense for your team, including:

- programming language and libraries
- project structure and module boundaries
- architecture approach:
  - batch vs “streaming-style” processing
  - pull-based execution vs other orchestration patterns
  - single process vs layered components
- data modeling style (normalized vs denormalized), as long as acceptance criteria are met
- error strategy: quarantine vs fail-fast (document your choice)

Pick the approach that is simplest, clearest, and most reliable within the 40-minute exercise.

---

## Deliverables

You will work through three user stories:

1. **US1 — Solution architecture**
   - Output: concise architecture write-up + schema + query examples
   - Recommended: diagram-as-code (Mermaid or PlantUML, C4-style encouraged)

2. **US2 — Pipeline implementation**
   - Output: runnable pipeline that ingests CSV, improves data quality, loads SQLite, emits summary

3. **US3 — Integration/functional tests**
   - Output: automated tests that prove key business rules end-to-end, beyond unit tests

---

## Definition of done

A team is “done” when they can show:

- a clear architecture description and schema (US1)
- an end-to-end run producing a SQLite output (US2)
- automated tests that validate the business rules (US3)

Partial progress is expected and acceptable in the timebox—prioritize a thin, end-to-end slice.

---

## AI playbook

### Recommended workflow

- Use **one model/agent to implement**, and after completion use **a second model/agent to review**.
  - Suggested strong options (if available): **Opus 45** and **GPT-5.2**
- While agents are running, keep momentum:
  - plan the next user story as a team
  - run parallel agents to review code quality and edge cases
  - run an agent focused on documentation clarity and concision
  - use ASTRA to score/critique the user stories and acceptance criteria (as a “product owner” lens)

### Diagram-as-code encouragement (US1)

As part of US1, generate a diagram using:

- **Mermaid** or **PlantUML**
- If you want a clean, enterprise pattern: ask for a **C4-style** diagram (Container-level is enough)

Agents are generally strong at producing diagram-as-code when the request is specific.

---

## Breakouts

During breakouts:

- Use pairing/mobbing however you prefer
- Keep a strong focus on “thin slice” delivery:
  - basic ingest → basic load → basic query → then quality rules and tests

Coach and Tech Program team will roam and help unblock.

---

## Plenary debrief & demos

Each team gets the opportunity to demonstrate:

- what you delivered (even partial)
- one technical highlight
- one AI workflow learning
- one quality improvement beyond unit tests

### Suggested demo structure (fast and concrete)

1. Show your diagram + architecture summary (US1)
2. Run one end-to-end pipeline command (US2)
3. Run tests and show what they validate (US3)
4. Show one query that demonstrates why SQLite is easier than CSV for the same question

---

## Suggested evidence for teams to capture (optional but helpful)

- A short architecture summary (screenshottable)
- A run summary (rows read / loaded / deduped / quarantined)
- A green integration test run
- 1–2 SQL queries demonstrating:
  - latest price per symbol
  - a time-range query
  - hourly aggregation / OHLC (if implemented)

---

## Repository contents

- `README.md` — this document (everything in one place)
- `data/source.csv` — starting dataset for teams
- `user-stories/` — detailed specs
  - `US1_solution-architecture.md`
  - `US2_pipeline-implementation.md`
  - `US3_tests-integration-functional.md`
