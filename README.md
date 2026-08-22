# Career Engine Showcase

Public proof layer for a real private Career Engine used inside the Luna ecosystem.

This repository is intentionally not the production source tree. The production implementation remains private because it contains live operational configuration, personal workflow state, Drive-backed records, receipts, and other information that should not be exposed publicly. This repo publishes the outward-safe architecture, representative data contracts, reliability evidence, examples, and case studies that demonstrate what the system can do.

## What the system does

The current Career Engine has grown beyond a simple job scraper. Its working flow is closer to:

`approved sources -> scheduled workers -> normalize/classify -> score/filter -> dedupe -> Drive-backed state -> receipts/checkpoints -> health rollup -> evidence matching -> human approval`

The system currently includes separate traditional-job and freelance/income discovery paths, deterministic replay behavior, receipt-backed worker health, controlled state advancement, evidence-based opportunity matching, and human-gated application preparation.

## Why this is portfolio-worthy

The project demonstrates production-oriented data and workflow engineering rather than only search automation:

- scheduled Python workers running on a local Linux system
- normalization and deterministic scoring of heterogeneous opportunity data
- deduplication and idempotent replay
- Drive-backed operational state
- execution receipts and checkpoint-controlled state transitions
- rollback/recovery when a production state update fails
- worker health derived from verified receipts rather than timer activity alone
- field-observed data-quality issues captured as patchwork instead of silently ignored
- evidence matching that connects job requirements to portfolio/skill proof
- explicit human approval boundaries before consequential actions

## Public architecture

```text
Approved public sources
        |
        v
Scheduled discovery workers
        |
        v
Normalize + classify + score
        |
        v
Deduplicate against authoritative state
        |
        v
Structured Drive-backed records
        |
        +--> execution receipts / checkpoints
        |          |
        |          v
        |     worker-health rollup
        |
        v
Evidence match / readiness
        |
        v
Human review and approval
```

See [docs/architecture.md](docs/architecture.md) for the current public-safe architecture and [docs/reliability-and-idempotency.md](docs/reliability-and-idempotency.md) for the reliability model.

## Evidence available in this repo

- `docs/architecture.md` — current public-safe system architecture
- `docs/data-flow.md` — pipeline/data-flow explanation
- `docs/reliability-and-idempotency.md` — dedupe, receipts, checkpoints, stale-worker detection, and rollback behavior
- `docs/verification.md` — what the public proof artifacts demonstrate and what is intentionally withheld
- `examples/sample_export_snapshot.json` — sanitized opportunity/export shape
- `examples/sample_worker_receipt.json` — sanitized execution receipt showing the audit contract
- `screenshots/` — public-safe interface/proof images already created for this showcase

## Production lessons already observed

### Idempotency
A verified replay can process the same input set and correctly write zero new records when every item is already represented. A production validation replay recognized 25 of 25 previously processed records as duplicates and added zero duplicate rows.

### Receipt-backed health
Worker health is based on the age and state of verified execution receipts, not merely whether a scheduler exists. During validation, a worker correctly moved to `STALE` when its last receipt aged past the allowed window and returned to `HEALTHY` after a new verified run.

### Controlled state advancement
A production checkpoint update once targeted the wrong spreadsheet row. The system returned to the previous verified checkpoint, the defect was corrected, and state advancement occurred only after a successful rerun and verified receipt.

### Field data quality
Live runs have also exposed classification edge cases. That distinction matters: transport/persistence can be technically correct while the semantic classification still needs improvement. Those observations are tracked as patchwork rather than hidden.

## Human-in-the-loop boundary

This is not an auto-apply engine.

The broader private system can discover opportunities, score them, connect requirements to portfolio evidence, identify gaps, and prepare application materials. Application submission and employer contact remain human decisions. Public examples never contain live candidate records, credentials, private application state, or employer-contact actions.

## Case study

The portfolio case study documents the engineering transition from script to production-minded system:

**From Script to System: Building a Career Data Pipeline I Can Trust**  
https://shortview231.github.io/posts/2026-08-22-from-script-to-system-career-data-pipeline.html

## Public/private boundary

**Private production layer:** real workers, real Drive integration, scheduler configuration, operational receipts, application/readiness state, local paths, credentials, and personal records.

**This public showcase:** sanitized architecture, representative schemas, examples, validation evidence, screenshots, lessons learned, and reproducible proof where it can be published safely.

Nothing is copied into this repository merely because it exists privately. Public material must be useful evidence and safe to expose.

## What this repo does not claim

- It is not the full Luna codebase.
- It does not publish private candidate/application records.
- It does not contain credentials, OAuth material, Drive IDs, local private paths, or raw operational logs.
- It does not automatically submit applications or contact employers.
- It is not presented as a finished commercial SaaS product.

## Source of truth

The production implementation is maintained privately within the Luna ecosystem. This repository is the curated, outward-safe engineering projection of that system.
