---
initiative: "url-shortening"
stage: 5-backlog
status: draft
authors: ["5-decompose"]
date: "2026-07-09"
sources: ["02-prd.md", "04-design-doc.md"]
---

# Epic 2: Provable non-tracking

**Board issue:** https://github.com/jmanuelrosa/shrnk/issues/8

## Goal

Make the non-tracking guarantee real and machine-verifiable, which is O2/KR2.2 (no-clicker-tracking verified: automated suite green plus an independent audit, `02-prd.md:29`) and the research-confirmed wedge: shrnk wins on provable non-tracking, not on being first (`01-research/summary.md:17`). The service records only aggregate, non-identifying counts, and a CI-blocking test suite fails the build if any clicker-identifying byte is persisted or logged at the application layer.

## PRD requirement coverage

- **R5** (`02-prd.md:60`): store no data that identifies or fingerprints the clicker; only aggregate, non-identifying counts permitted.
- **R9** (`02-prd.md:64`): the R5 guarantee is covered by an automated test suite that fails if the application collects clicker-identifying data (necessary, not sufficient; the deployment-surface layer lives in Epic 3).

## Stories (ordered)

1. [story-2.1.md](story-2.1.md) - Application non-tracking guarantee + R9 suite (schema, marker, header layers) - L
2. [story-2.2.md](story-2.2.md) - Aggregate-only metrics and homepage transparency stats - S
