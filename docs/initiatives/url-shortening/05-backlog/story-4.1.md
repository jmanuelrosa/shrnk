---
initiative: "url-shortening"
stage: 5-backlog
status: draft
authors: ["5-decompose", "ac-writer"]
date: "2026-07-09"
sources: ["02-prd.md", "04-design-doc.md"]
---

# Story 4.1: Global creation rate limit + freeze switch

<!-- A vertical slice: cuts through every layer end-to-end and is demoable on its own. If it only touches one layer, it is a task inside some other story, not a story. -->

| Field | Value |
|---|---|
| Epic | epic-4.md |
| PRD requirements | R2, R5, R7 |
| Size hint | M |
| Depends on | story-1.1.md |
| Board issue | https://github.com/jmanuelrosa/shrnk/issues/18 |

## User story

As an operator of the hosted instance, I want an instance-wide creation rate limit and an emergency freeze switch that never touch clicker or creator identity, so that I can blunt an abuse wave on the no-auth endpoint while redirects keep working, without storing who anyone is.

## Acceptance criteria

<!-- Filled by ac-writer. Every AC has an id and traces to a PRD requirement. -->

### AC-4.1.1 (R5)

- **Given** the instance-wide creation token bucket has already been driven near its limit by one caller
- **When** a second, distinguishable caller (different source, no shared credentials) sends a creation request
- **Then** the second caller can be rejected purely because the shared, global count is exhausted, and no separate per-caller or per-IP counter exists that would have let the second caller succeed independently

### AC-4.1.2 (R2)

- **Given** the global creation rate limit has been exceeded
- **When** a caller (web or API, no credentials) sends a creation request
- **Then** the response is `429` with a `Retry-After` header, and no link is created

### AC-4.1.3 (R2)

- **Given** `CREATES_ENABLED=false`
- **When** a caller (web or API, no credentials) sends a creation request
- **Then** the response is `503` and no link is created

### AC-4.1.4 (R5)

- **Given** the rate limiter and the `CREATES_ENABLED` freeze switch enforcing their limits
- **When** their internal state is inspected after multiple callers have been rate-limited or frozen out
- **Then** it contains only an aggregate counter and a boolean flag, with no client IP, session, or other per-caller identifier stored anywhere

### AC-4.1.5 (R7)

- **Given** an existing short link, and either the creation rate limit is currently exceeded or `CREATES_ENABLED=false`
- **When** a client sends `GET /{code}` to resolve that existing link
- **Then** the response is still `301` to the original destination, i.e. resolves are never throttled or frozen regardless of the creation-side rate limit or freeze switch state

## Design / UX note

No UI; behavior on the create path plus operator env flags, from Proposed approach item 7 (`04-design-doc.md:108`, `04-design-doc.md:111`). Response codes are the `429` + `Retry-After` and `503` in the Data & API sketch (`04-design-doc.md:227`).

## Notes

- Instance-wide in-memory token bucket on creation (web + API), config-driven: `RATE_LIMIT_CREATES_PER_MIN` and `RATE_LIMIT_BURST` (`04-design-doc.md:108`, `04-design-doc.md:115`). Not per-IP: even RAM-only IP buckets would blur the aggregate-only claim (R5, `04-design-doc.md:183`, ADR-0006).
- Exceeding the limit returns `429` with `Retry-After` (`04-design-doc.md:108`).
- Resolves are never rate limited (R7 durability bias, `04-design-doc.md:108`).
- `CREATES_ENABLED=false` freezes all creation (create returns `503`) while resolves continue, the emergency posture that honors R7 during an incident (`04-design-doc.md:111`, `02-prd.md:62`).
- Accepted cost carried in the design: a global limit lets one abuser starve legitimate creators until the freeze/deny tooling reacts (`04-design-doc.md:186`, `04-design-doc.md:287`).
