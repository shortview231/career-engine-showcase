# Overview

`career-engine-showcase` is the public baseline for a real career discovery and scoring engine that supports Luna-adjacent workflows.

## What is credible today

- A working CLI-driven pipeline already exists
- Listings are normalized and stored in SQLite
- Scoring and prioritization are rule-based rather than hand-waved
- Deterministic exports are part of the system contract
- Public-safe proof artifacts demonstrate the workflow shape without exposing private candidate data

## What this public repo is showing

The goal of this repository is not to mirror the entire private working tree. Its purpose is to make the system legible in public:

- the pipeline shape
- the architectural framing
- the export-oriented workflow
- the proof layer for review queues, listing triage, and packet-linked drafting

## Why the public baseline matters

This repo makes the system easier to evaluate for hiring managers, collaborators, and clients who need to understand what has actually been built. Instead of claiming a polished end-user product, it shows the underlying engineering structure that turns job discovery into a repeatable workflow.

## Current public boundary

- no live candidate identifiers
- no private application records
- no login-required scraping
- no claims of a complete public UI

## Demonstration pack

The public proof pack currently includes:

- architecture and workflow notes in `docs/`
- sanitized proof visuals in `screenshots/`
- a safe example export snapshot in `examples/sample_export_snapshot.json`

This keeps the repo concrete enough to inspect while preserving privacy and staying truthful about current scope.
