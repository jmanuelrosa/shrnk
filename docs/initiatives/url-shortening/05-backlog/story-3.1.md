---
initiative: "url-shortening"
stage: 5-backlog
status: draft
authors: ["5-decompose", "ac-writer"]
date: "2026-07-09"
sources: ["02-prd.md", "04-design-doc.md"]
---

# Story 3.1: Self-host artifacts + deployment-surface non-tracking test

<!-- A vertical slice: cuts through every layer end-to-end and is demoable on its own. If it only touches one layer, it is a task inside some other story, not a story. -->

| Field | Value |
|---|---|
| Epic | epic-3.md |
| PRD requirements | R6, R5, R9 |
| Size hint | L |
| Depends on | story-1.1.md, story-2.1.md |
| Board issue | https://github.com/jmanuelrosa/shrnk/issues/17 |

## User story

As a self-hoster, I want to deploy the full service from published artifacts with a single command and verify for myself that nothing about clickers is logged anywhere in the deployment, so that I can run and trust shrnk without depending on any shrnk-operated backend.

## Acceptance criteria

<!-- Filled by ac-writer. Every AC has an id and traces to a PRD requirement. -->

### AC-3.1.1 (R6)

- **Given** only the published open-source artifacts (source, container image, `docker-compose.yml`, `Caddyfile`, self-host guide) and no shrnk-operated backend
- **When** a third party runs `docker compose up` per the self-host guide
- **Then** the full stack (app + reverse proxy) starts and successfully serves a link creation request and its subsequent redirect

### AC-3.1.2 (R6)

- **Given** the running self-hosted stack
- **When** its configuration is inspected
- **Then** every configurable value (e.g. `PORT`, `BASE_URL`, `DATABASE_PATH`) is set via environment variables only, with no network call to, or dependency on, any shrnk-operated service

### AC-3.1.3 (R5)

- **Given** the self-hosted stack running behind the shipped Caddy reverse proxy
- **When** the story-2.1 marker-value create-and-redirect test is executed through Caddy
- **Then** no marker value appears in any container's output, and Caddy writes no access log entries at all

### AC-3.1.4 (R9)

- **Given** the R9 deployment-surface test in CI (or run by an operator) against the shipped `docker-compose.yml` and `Caddyfile`
- **When** it runs the marker test through the composed stack
- **Then** it fails if any marker value appears in any container's output, proving the R5 non-tracking guarantee holds across the full documented deployment surface, not only the application layer

## Design / UX note

No app UI; the deliverables are the distribution artifacts and their runbook in Proposed approach item 10 and Distribution (`04-design-doc.md:126-129`), plus the fourth R9 layer, the deployment-surface test in item 9.4 (`04-design-doc.md:124`). The self-host guide is the user-facing surface.

## Notes

- Artifacts (R6): source, a multi-arch (`amd64`+`arm64`) `oven/bun`-based container image as the primary artifact, `docker-compose.yml` pairing app + Caddy, the `Caddyfile` with access logs OFF and TLS/HSTS on, and a self-host guide (`04-design-doc.md:126-128`).
- Runs with no shrnk-operated backend and no telemetry/phone-home in this cut (R6, `04-design-doc.md:48`, `02-prd.md:61`).
- Configuration is twelve-factor env vars only, no hardcoded values; the guide documents `PORT`, `BASE_URL`, `DATABASE_PATH`, and the operational flags (`04-design-doc.md:114-116`).
- R9 layer 4 (deployment-surface): `docker compose up` the shipped compose file, run the story-2.1 marker test through Caddy, assert Caddy writes no access log and no marker appears in any container output; this is what extends the R5 claim from application-level to the full documented deployment surface (R5/R9, `04-design-doc.md:124`, `02-prd.md:60`), and is the artifact the KR2.2 independent audit inspects.
- Size L, not split: the deployment-surface proof cannot exist without the shipped compose + Caddy artifacts, so bundling the artifacts with the test that verifies them is the minimal complete "a third party can deploy and verify non-tracking" slice.
