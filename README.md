# Career Engine Showcase

Public-facing baseline repository for Luna's career discovery and scoring engine.

This repo documents the job discovery pipeline that already exists in the adjacent `Luna_Career_Scraper` workspace. It is intentionally conservative: the first baseline focuses on architecture, scoring rules, export shape, and source policy rather than pretending the project is a polished product.

## What exists today

- Public job discovery pipeline with the stages `discover -> normalize -> dedupe -> score -> shortlist -> export`
- SQLite-backed system of record
- Deterministic JSON export contract
- Source adapters for public-facing job boards and hosted ATS platforms
- Fixture-backed testing mode for safe local development
- Packets linkage and structured resume-draft workflow in active internal use

## What this repo does not claim yet

- It is not the full Luna UI codebase
- It is not an auto-apply engine
- It does not include protected or login-required scraping
- It does not publish live personal job-application data

## Source of truth

The current implementation source lives in `~/Desktop/Projects/Luna_Career_Scraper`.
This public repo is the outward-facing baseline layer derived from that working system.

## Proof layer

- `screenshots/career-home-demo.svg` demonstrates run-state and prioritization metrics
- `screenshots/job-listings-demo.svg` demonstrates listing triage and job-detail metadata
- `screenshots/packets-and-draft-demo.svg` demonstrates packet linkage and structured resume-draft output
- `docs/verification.md` explains what each proof artifact validates

## Current Journal-Driven Emphasis

- Multi-repo journal-driven publishing now feeds public repo shadow refreshes and portfolio publishing from one structured source.
- Finalized multi-repo journal-driven publishing so one structured journal source can target all active public repo baselines and the portfolio/pages path.
- Verified journal-driven generation across career-engine-showcase, wallet-engine-public, retail-operations-simulator, and portfolio publishing inputs.
- Confirmed mirror-backed export workflow remains the controlled path for shadow refreshes and pending bundle generation.
- Marked the multi-repo journal-driven publishing workflow as fully live across career-engine-showcase, wallet-engine-public, retail-operations-simulator, and the portfolio/pages...
