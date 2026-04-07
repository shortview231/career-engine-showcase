# Overview

`career-engine-showcase` is the public baseline for the career discovery and scoring engine that feeds Luna-adjacent workflows.

The strongest truthful claims supported by the current workspace are:

- A real CLI-driven pipeline already exists
- The pipeline stores state in SQLite and emits deterministic JSON snapshots
- Scoring is rule-based and documented
- Public-only, low-volume, terms-respecting collection is the intended collection policy

## Current evidence

- README summary: # Luna Career Scraper Public job discovery and scoring pipeline for Luna-adjacent workflows. This repository is responsible for: - discovering public job postings - normalizing source payloads into stable job records - deduplicating overlapping postings - scoring jobs against a local fit profile...
- Architecture note: # Architecture The v1 pipeline is: `discover -> normalize -> dedupe -> score -> shortlist -> export` SQLite is the system of record. JSON exports are generated per run under `exports/runs/<run_id>/`.
- Export contract note: # Export Contract Exports are deterministic JSON snapshots with the top-level envelope: ```json { "source": "luna_career_scraper", "snapshot_at": "2026-03-30T23:00:00Z", "records": [] } ``` Candidate records now also expose first-class p...
- Scoring note: # Scoring The scoring engine uses weighted additive scoring with explicit penalties and a balanced pass gate.
- Source policy note: # Source Policy Only public-facing, low-volume, terms-respecting collection is in scope. Login-required scraping and anti-TOS work are out of scope.

## Public baseline posture

The first export does not try to mirror the full private working tree. It exposes the system shape, scope boundaries, and current workflow truthfully so the public repo starts from credibility rather than surface polish.

## Recent Journal-Derived Work

- Initial journal-driven repo baseline wiring
- Journal-driven repo generation implemented
- Mirror-backed export architecture active
- Repo baseline generation now wired to LV_JOURNAL.json
