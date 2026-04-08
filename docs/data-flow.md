# Data Flow

## Public-safe system story

The career engine is a structured pipeline that converts source listings into ranked review queues and packet-linked job records.

## High-level stages

1. Discover listings from configured public-facing sources.
2. Normalize records into a consistent internal schema.
3. Dedupe repeated listings and preserve best-source metadata.
4. Score roles by fit/risk/priority bands.
5. Route records into shortlist and review buckets.
6. Link accepted records to packet and structured draft workflows.
7. Export deterministic snapshots for downstream documentation/reporting.

## Public boundary

- This repo documents behavior and evidence, not live private records.
- Demonstration screenshots are sanitized proxy visuals.
- Resume draft evidence is redacted and never publishes private contact details.
