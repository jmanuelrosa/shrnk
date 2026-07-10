---
initiative: "url-shortening"
stage: 5-backlog
status: draft
authors: ["5-decompose", "ac-writer"]
date: "2026-07-09"
sources: ["02-prd.md", "04-design-doc.md"]
---

# Story 1.4: Opt-in expiry and durability semantics

<!-- A vertical slice: cuts through every layer end-to-end and is demoable on its own. If it only touches one layer, it is a task inside some other story, not a story. -->

| Field | Value |
|---|---|
| Epic | epic-1.md |
| PRD requirements | R7 |
| Size hint | S |
| Depends on | story-1.1.md |
| Board issue | https://github.com/jmanuelrosa/shrnk/issues/14 |

## User story

As a creator, I want links to keep resolving forever by default and to set an expiry only when I explicitly choose one, so that my links never silently rot and I am told at creation time if and when a link will stop working.

## Acceptance criteria

<!-- Filled by ac-writer. Every AC has an id and traces to a PRD requirement. -->

### AC-1.4.1 (R7)

- **Given** a creation request that does not include `expiresAt`
- **When** the link is created
- **Then** the success response echoes `"expiresAt": null` and the stored record's `expires_at` column is `NULL`

### AC-1.4.2 (R7)

- **Given** a creation request that includes a valid future `expiresAt` value
- **When** the link is created
- **Then** the success response echoes back the same effective `expiresAt` value, telling the creator at creation time when the link will stop working

### AC-1.4.3 (R7)

- **Given** a link created with no expiry (default)
- **When** it is resolved repeatedly over time
- **Then** every resolve continues to return `301` to the original destination; the link never stops resolving on its own

### AC-1.4.4 (R7)

- **Given** a link created with an `expiresAt` value that has since elapsed
- **When** a client requests `GET /{code}` for it
- **Then** the response is `410`, not a silent failure and not a redirect to the original destination

## Design / UX note

`expiresAt` is an optional field on `POST /api/links`; the success response echoes the effective expiry (`null` when none) so the creator is told at creation time (`04-design-doc.md:227`). Uses the `expires_at` column already defined in migration `0001_links.sql` (`04-design-doc.md:209`). An expired code resolves to `410` alongside the disabled-code path (`04-design-doc.md:98`).

## Notes

- Default is no expiry (`expires_at` NULL = never); any expiry is opt-in and stated back to the creator at creation (R7, `02-prd.md:62`).
- A non-expired link keeps resolving for the life of the instance; durability is scoped to instance uptime, not a shrnk-operated backend (R7, `02-prd.md:62`).
- Expired code returns `410` (not a silent failure or wrong destination), consistent with the disabled-code takedown path in story-4.3 (`04-design-doc.md:98`).
- Validation of the `expiresAt` value (well-formed future ISO 8601 UTC) rides on the story-1.2 validation path.
