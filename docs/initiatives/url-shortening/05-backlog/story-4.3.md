---
initiative: "url-shortening"
stage: 5-backlog
status: draft
authors: ["5-decompose", "ac-writer"]
date: "2026-07-09"
sources: ["02-prd.md", "04-design-doc.md"]
---

# Story 4.3: Admin takedown CLI, 410 disabled links, API enable gate

<!-- A vertical slice: cuts through every layer end-to-end and is demoable on its own. If it only touches one layer, it is a task inside some other story, not a story. -->

| Field | Value |
|---|---|
| Epic | epic-4.md |
| PRD requirements | R2 |
| Size hint | M |
| Depends on | story-1.1.md |
| Board issue | https://github.com/jmanuelrosa/shrnk/issues/20 |

## User story

As an operator, I want a host-side command to disable an abusive link (turning it into a 410) and a switch to keep the API off until the abuse posture is ready, so that the no-auth API (R2) can launch safely and web creation can ship ahead of it.

## Acceptance criteria

<!-- Filled by ac-writer. Every AC has an id and traces to a PRD requirement. -->

### AC-4.3.1 (R2)

- **Given** `API_ENABLED=true` (default)
- **When** a caller with no credentials sends a JSON `POST /api/links` request with a well-formed URL
- **Then** the response is `201 Created`, confirming the no-auth API endpoint accepts traffic when the gate is open

### AC-4.3.2 (R2)

- **Given** `API_ENABLED=false`
- **When** a caller sends a JSON `POST /api/links` request (`Content-Type`/`Accept: application/json`) with a well-formed URL
- **Then** the request is refused (`404`) and no link is created, so the no-auth API endpoint does not launch until the operator enables it

### AC-4.3.3 (R2)

- **Given** `API_ENABLED=false`
- **When** a visitor submits the web creation form (form-encoded POST, `Accept: text/html`) to the same creation endpoint
- **Then** the link is created successfully (`201`/HTML result page), confirming web creation ships independently of the API gate

### AC-4.3.4 (R2)

- **Given** a link the operator has disabled via `bun run admin disable <code> --reason <text>`
- **When** a client sends `GET /{code}` to resolve it
- **Then** the response is `410` with a static explanation page body, not a redirect and not a silent `404`

### AC-4.3.5 (R2)

- **Given** the same disable action
- **When** the stored link record is inspected afterward
- **Then** only its `disabled_at` and `disabled_reason` columns have changed, with no clicker- or creator-identifying data recorded as part of the takedown, keeping the abuse-posture gate for R2 compatible with R5

## Design / UX note

No HTTP admin surface by design; administration is a host-shell CLI (`04-design-doc.md:110`, `04-design-doc.md:235`, `04-design-doc.md:247`). Disabled and takedown behavior returns `410` with a static explanation page (`04-design-doc.md:98`, `04-design-doc.md:228`). The `API_ENABLED` gate is Proposed approach item 8 (`04-design-doc.md:116`).

## Notes

- Admin CLI (host-side, not HTTP): `bun run admin disable <code> --reason <text>`, `bun run admin inspect <code>`, `bun run admin stats`; `disable` flips `disabled_at`/`disabled_reason` so the link resolves to `410` (`04-design-doc.md:110`, `04-design-doc.md:235`).
- No privileged HTTP surface means no admin login to phish or brute-force (`04-design-doc.md:247`).
- `API_ENABLED` env gate lets the hosted instance ship R1 (web) before R2 (API), operationalizing the PRD's sequencing gate: the API does not launch until the abuse-posture checklist passes (R2, `04-design-doc.md:116`, `02-prd.md:106-107`).
- Bounded 24h redirect cache means a takedown propagates to clients within a day (`04-design-doc.md:95`, `04-design-doc.md:252`); the hosted instance also documents an abuse-report contact and a takedown runbook exercised before R2 launch (`04-design-doc.md:110`).
