# Career Engine Showcase

Public-facing baseline repository for Luna's career discovery and scoring engine.

This repo documents the job discovery pipeline that already exists in the adjacent `Luna_Career_Scraper` workspace. It is intentionally conservative: the first baseline focuses on architecture, scoring rules, export shape, and source policy rather than pretending the project is a polished product.

## What exists today

- Public job discovery pipeline with the stages `discover -> normalize -> dedupe -> score -> shortlist -> export`
- SQLite-backed system of record
- Deterministic JSON export contract
- Source adapters for public-facing job boards and hosted ATS platforms
- Fixture-backed testing mode for safe local development

## What this repo does not claim yet

- It is not the Luna UI
- It is not an auto-apply engine
- It does not include protected or login-required scraping
- It does not publish live personal job-application data

## Source of truth

The current implementation source lives in `~/Desktop/Projects/Luna_Career_Scraper`.
This public repo is the outward-facing baseline layer derived from that working system.
{render_recent_work_section(aggregate, "Current Journal-Driven Emphasis")}
