# Career Engine Showcase

Public-facing baseline for a real career discovery and scoring engine used in Luna-adjacent workflows.

This repository is intentionally honest about its role. It is not presented as a finished SaaS product or a complete application stack. It is the public engineering layer for an existing working system that already handles structured job discovery, ranking, export generation, and packet-linked review workflows in the adjacent `Luna_Career_Scraper` workspace.

## Why This Matters

Most job-search tooling is either shallow automation or private operator logic that is hard to evaluate. This repo is meant to show a more engineering-driven alternative:

- job discovery treated as a repeatable pipeline instead of ad hoc browsing
- scoring and prioritization framed as a documented system
- exportable outputs that can support review, reporting, and downstream workflow tooling
- a proof layer that demonstrates the shape of the engine without exposing private candidate data

## What Exists Today

- A real pipeline with the stages `discover -> normalize -> dedupe -> score -> shortlist -> export`
- SQLite-backed local system of record
- Deterministic JSON export contract
- Source adapters for public-facing job boards and hosted ATS platforms
- Fixture-backed testing mode for safe local development
- Packet linkage and structured resume-draft workflow in active internal use

## Compact Architecture Flow

`discover -> normalize -> dedupe -> score -> shortlist -> packet/draft linkage -> export`

At a high level, the engine collects public listings, normalizes them into a stable schema, removes overlap, scores roles against a fit model, routes them into review queues, links viable records into packet-oriented workflow steps, and emits deterministic exports for downstream use.

## Proof Layer

- `screenshots/career-home-demo.svg` shows run-state, priority buckets, and review queue metrics
- `screenshots/job-listings-demo.svg` shows listing triage, fit-tier tagging, and detail-view metadata
- `screenshots/packets-and-draft-demo.svg` shows packet linkage and structured resume-draft workflow
- `docs/verification.md` explains what each public proof artifact is meant to validate
- `examples/sample_export_snapshot.json` provides a safe example of the export shape

## Public Positioning

This repo is strongest when read as a credible engineering baseline:

- the working implementation exists elsewhere and is not being misrepresented here
- the architecture, export model, and proof artifacts are public-safe
- the repository documents a real system direction with visible operational depth
- the public boundary is explicit: no private candidate records, no login-required scraping, and no fake product polish

## What This Repo Does Not Claim

- It is not the full Luna UI codebase
- It is not an auto-apply engine
- It does not include protected or login-required scraping
- It does not publish live personal job-application data

## Source of Truth

The current implementation source lives in `~/Desktop/Projects/Luna_Career_Scraper`.
This repository is the outward-facing baseline derived from that working system.

## Recommended GitHub Metadata

- Description: `Public baseline for a career discovery and scoring engine with pipeline docs, proof artifacts, and export-oriented workflow framing.`
- Website: `https://shortview231.github.io/`
- Topics: `career-engine`, `job-discovery`, `scoring-engine`, `workflow-automation`, `sqlite`, `data-pipeline`, `portfolio`, `proof-pack`
