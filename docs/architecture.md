# Architecture

## Current system shape

The working implementation lives in `Luna_Career_Scraper` and follows a linear pipeline:

`discover -> normalize -> dedupe -> score -> shortlist -> export`

## Core implementation pieces already present

- CLI entrypoint in `src/luna_career_scraper/cli.py`
- SQLite migration and schema support under `src/luna_career_scraper/db/`
- Pipeline stages under `src/luna_career_scraper/pipeline/`
- Source adapters under `src/luna_career_scraper/sources/`
- Rule modules under `src/luna_career_scraper/rules/`
- Fixture-backed test coverage under `src/luna_career_scraper/tests/`

## Data contract

The exported snapshot contract is deterministic JSON with a top-level source marker, snapshot timestamp, and record list. The documented export shape already includes prioritization metadata such as role tiering, fit bands, and target priority buckets.

## Safety posture

- Public, low-volume, terms-respecting collection only
- No login-required scraping
- No direct Luna UI ownership in this repo
- No personal application records or private operator data in the public baseline
