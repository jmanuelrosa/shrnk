---
initiative: "url-shortening"
stage: 5-backlog
status: draft
authors: ["5-decompose"]
date: "2026-07-09"
sources: ["02-prd.md", "04-design-doc.md"]
---

# Epic 3: Self-hostable one-artifact distribution

**Board issue:** https://github.com/jmanuelrosa/shrnk/issues/9

## Goal

Ship the service as published, open-source artifacts a third party can run with no shrnk-operated backend, which is O2/KR2.1 (self-hosted instances running, `02-prd.md:28`) and the trust signal Bet 2 rests on: a single, easy-to-run instance (`docs/strategy/strategy.md:29`). The same shipped compose + Caddy artifacts carry the deployment-surface layer of the non-tracking proof, extending the R5 claim from "application-level" to the full documented deployment (`02-prd.md:60`).

## PRD requirement coverage

- **R6** (`02-prd.md:61`): full service deployable and runnable by a third party from published open-source artifacts, no dependency on a shrnk-operated backend.
- **R5** (`02-prd.md:60`): the non-tracking guarantee covers the full documented deployment surface (reverse proxy, host logging), not only application storage.
- **R9** (`02-prd.md:64`): the deployment-surface test layer (docker compose + Caddy) that makes the R5 claim verifiable end to end.

## Stories (ordered)

1. [story-3.1.md](story-3.1.md) - Self-host artifacts + deployment-surface non-tracking test - L
