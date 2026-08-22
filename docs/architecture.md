# Architecture

## Current public-safe system shape

The production Career Engine is maintained privately inside Luna. This showcase documents the architecture without exposing live personal data, credentials, Drive identifiers, scheduler secrets, or private application state.

```text
Approved public sources
        |
        v
Scheduled discovery workers
        |
        v
Normalize / classify / score
        |
        v
Deduplicate against authoritative state
        |
        v
Structured Drive-backed records
        |
        +--> execution receipts + checkpoints
        |             |
        |             v
        |        daily health / rollup
        |
        v
Evidence matching + readiness
        |
        v
Human approval boundary
```

## Discovery workers

The system uses separate discovery paths for traditional employment and freelance/income opportunities. Workers execute on a local Linux runtime against approved source adapters and write normalized records only after validation and deduplication.

## Deterministic processing

Each opportunity is transformed into a stable internal record before downstream decisions. The important engineering properties are:

- normalized fields from heterogeneous source formats
- deterministic scoring/classification rules
- dedupe before authoritative writes
- idempotent replays
- explicit source/provenance fields where available

## Drive-backed operational state

Google Drive is used as an authoritative structured data layer for the broader career workflow. Public examples in this repository use fabricated identifiers and sanitized data. The live Drive sheet IDs, personal application records, account identifiers, and private paths are intentionally excluded.

## Receipts and checkpoints

A scheduler firing is not considered proof of success. Successful work emits a receipt that records enough information to determine what actually happened. State changes such as rotation/checkpoint advancement occur only after the relevant execution succeeds and the resulting state can be verified.

This separates:

- timer activity
- worker execution
- successful processing
- duplicate-only runs
- stale workers
- failed/no-signal states

## Health rollup

The monitoring layer derives worker health from verified receipts and their timestamps rather than assuming an enabled timer equals a healthy pipeline. This supports states such as `HEALTHY`, `STALE`, `FAILED`, and `NO_SIGNAL`.

## Evidence and readiness layer

Downstream analysis connects job requirements to known portfolio/project evidence and skill records. The purpose is not to manufacture qualifications. A recommendation is expected to preserve provenance so a claimed match can be traced to actual evidence.

## Human approval boundary

Consequential actions remain human-gated. The system can assist with discovery, prioritization, evidence matching, readiness, and application-package preparation, but application submission and employer contact are intentionally outside autonomous execution.

## Public/private boundary

The private implementation contains the real runtime, operational integrations, state, and personal records. This public repository contains only curated architecture, representative examples, validation evidence, and public-safe proof.
