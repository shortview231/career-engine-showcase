# Reliability and Idempotency

## Why this exists

A discovery pipeline is only useful if repeated execution is safe and its state can be trusted. The Career Engine therefore treats reliability as part of the product, not as an afterthought.

## Idempotent replay

Repeated runs frequently encounter the same opportunity records. Before an authoritative write, the worker compares normalized records against existing state and rejects duplicates.

A validated replay processed 25 previously known records and correctly added zero duplicate rows. That is considered a successful result: the worker ran, evaluated the input, determined no state change was necessary, and preserved the dataset.

## Receipts as execution evidence

A scheduler event does not prove downstream work completed. Successful worker runs emit verifiable receipts that represent the actual execution outcome.

A sanitized example receipt is available in `examples/sample_worker_receipt.json`.

Receipts support questions such as:

- Did the worker actually run?
- Was the run verified?
- How many records were scanned?
- How many were added or deduplicated?
- What checkpoint/state was associated with the run?
- When did the last trustworthy execution occur?

## Checkpoint-controlled state

Workflow state should not advance just because an attempt occurred.

During production cutover, a checkpoint update targeted an incorrect spreadsheet row. The system returned to the previous verified state, the defect was corrected, and the rotation advanced only after the corrected execution produced a verified receipt.

The lesson encoded in the design is simple:

> State advances after verification, not after an attempt.

## Worker health

Health classification is derived from receipt evidence rather than scheduler configuration alone.

A worker with an enabled timer but an old or missing verified receipt can be classified as stale/no-signal. During validation, one worker moved to `STALE` when its receipt aged past the expected window and returned to `HEALTHY` after a new verified run was observed.

## Field-quality patchwork

Reliability also means distinguishing transport success from semantic correctness.

A worker can successfully fetch, normalize, and persist a record while still classifying that record imperfectly. Live use exposed examples where traditional employment postings appeared in a freelance-oriented path. Those observations are treated as data-quality patchwork, not hidden as if successful execution guaranteed perfect classification.

## Public boundary

This document describes behavior and validation outcomes without publishing live worker IDs, Drive identifiers, personal opportunity records, credentials, or operational logs.
