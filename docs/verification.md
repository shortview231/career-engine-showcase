# Verification

## What this public proof layer is meant to validate

This repository is a sanitized projection of a real private Career Engine. The public artifacts are designed to prove engineering capabilities without publishing private candidate data or operational secrets.

## Reliability evidence represented publicly

The current private system has demonstrated these behaviors during controlled and production validation:

- deterministic normalization and scoring
- deduplication before writes
- identical replay with zero duplicate additions when inputs are already known
- verified execution receipts
- checkpoint/state advancement only after successful work
- rollback/recovery after an incorrect checkpoint write
- worker-health classification from receipt age/state rather than scheduler activity alone
- transition from `STALE` back to `HEALTHY` after a new verified receipt
- human approval boundaries before application-package or external actions
- field observation of semantic classification problems without hiding them

The public repo describes those behaviors and provides sanitized examples. It does not publish the underlying live records.

## Existing screenshot proof

- `screenshots/career-home-demo.svg`
  - run-state, priority buckets, and review queue summary
- `screenshots/job-listings-demo.svg`
  - listing triage, fit-tier tagging, and detail metadata/state actions
- `screenshots/packets-and-draft-demo.svg`
  - packet linkage and structured resume-draft workflow

These screenshots reflect an earlier visible proof layer and remain useful historical evidence. The production architecture has since expanded to include scheduled workers, receipts/checkpoints, health rollups, and evidence/readiness logic.

## Example contracts

- `examples/sample_export_snapshot.json`
  - safe example of an opportunity/export record
- `examples/sample_worker_receipt.json`
  - safe example of a worker execution receipt

## Safety checks for public material

Public artifacts must not include:

- personal contact details beyond information intentionally published on the portfolio
- live Drive IDs or private URLs
- OAuth/client secrets, tokens, credentials, or service-account material
- local private filesystem paths
- real candidate/application identifiers
- private employer-contact history
- raw operational logs containing personal state
- anything that would allow a public reader to operate the private system

## Interpretation rule

A public artifact proves only what it directly demonstrates. The showcase should not imply that public sample data are live data, that private capabilities are available as a hosted service, or that the system autonomously submits applications.

## Result

The goal is high-fidelity engineering proof with a deliberately smaller public surface than the private production system.
