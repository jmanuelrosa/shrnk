---
initiative: "url-shortening"
stage: 5-backlog
status: draft
authors: ["5-decompose", "ac-writer"]
date: "2026-07-09"
sources: ["02-prd.md", "04-design-doc.md"]
---

# Story 2.2: Aggregate-only metrics and homepage transparency stats

<!-- A vertical slice: cuts through every layer end-to-end and is demoable on its own. If it only touches one layer, it is a task inside some other story, not a story. -->

| Field | Value |
|---|---|
| Epic | epic-2.md |
| PRD requirements | R5 |
| Size hint | S |
| Depends on | story-1.1.md, story-1.3.md |
| Board issue | https://github.com/jmanuelrosa/shrnk/issues/16 |

## User story

As an operator and a visitor, I want instance-level counts exposed (a metrics endpoint and a public stats line) with no per-link or per-client dimension, so that shrnk can be measured and shown to be transparent without the counters becoming a tracking side channel.

## Acceptance criteria

<!-- Filled by ac-writer. Every AC has an id and traces to a PRD requirement. -->

### AC-2.2.1 (R5)

- **Given** `METRICS_ENABLED=true`
- **When** a client sends `GET /metrics`
- **Then** the response is `200` Prometheus text exposing only instance-level counters (e.g. links created, resolves served, 4xx/5xx counts, rate-limit rejections), with no per-link or per-client label on any metric

### AC-2.2.2 (R5)

- **Given** `METRICS_ENABLED=false` (or unset)
- **When** a client sends `GET /metrics`
- **Then** the response is `404`

### AC-2.2.3 (R5)

- **Given** the shrnk homepage
- **When** a visitor loads it
- **Then** it displays a stats line showing only aggregate totals (total links created, total resolves), with no per-link or per-clicker figure anywhere on the page

### AC-2.2.4 (R5)

- **Given** several links created and resolved by different, distinguishable callers
- **When** the metrics and homepage stats are computed
- **Then** every exposed number is an aggregate sum (e.g. derived from summed `hit_count` values or in-process counters), with no field in either surface keyed to a specific client, IP, or individual link

## Design / UX note

Adds the env-gated `GET /metrics` (Prometheus text) and the homepage transparency stats line to the story-1.3 page (`04-design-doc.md:131-135`). The stats line (total links, total resolves) doubles as KR1.1's measurement source (`02-prd.md:27`, `04-design-doc.md:135`).

## Notes

- Metrics are instance-level counters only: links created, resolves served, 4xx/5xx counts, rate-limit rejections. No per-link and no per-client dimension, so the endpoint cannot become a tracking channel (R5, `04-design-doc.md:131-134`).
- The endpoint is gated by `METRICS_ENABLED`; returns `404` when disabled (`04-design-doc.md:230`).
- The homepage stats line shows only aggregate totals (`04-design-doc.md:135`); these aggregates are the permitted form of usage data under R5 (`02-prd.md:35`, `02-prd.md:60`).
- Counters are derived from aggregate state (e.g. `hit_count` sums, in-process counters), never from per-request identity.
