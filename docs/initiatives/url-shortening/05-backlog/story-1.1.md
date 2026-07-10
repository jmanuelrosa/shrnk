---
initiative: "url-shortening"
stage: 5-backlog
status: draft
authors: ["5-decompose", "ac-writer"]
date: "2026-07-09"
sources: ["02-prd.md", "04-design-doc.md"]
---

# Story 1.1: API create + redirect walking skeleton (foundational)

<!-- A vertical slice: cuts through every layer end-to-end and is demoable on its own. If it only touches one layer, it is a task inside some other story, not a story. -->

| Field | Value |
|---|---|
| Epic | epic-1.md |
| PRD requirements | R2, R3, R4, R7 |
| Size hint | L |
| Depends on | none |
| Board issue | https://github.com/jmanuelrosa/shrnk/issues/11 |

<!-- Foundational slice: this is the walking skeleton the whole backlog builds on. It stands up the shared infrastructure (Bun.serve router, bun:sqlite wrapper + migration runner + the links table, /healthz) as the price of delivering the first complete path, rather than as a layer-only scaffold story with no requirement. -->

## User story

As a caller with no account, I want to POST a long URL to a public endpoint and get back a short code that redirects to my URL, so that the foundational create-and-resolve path exists end to end.

## Acceptance criteria

<!-- Filled by ac-writer. Every AC has an id and traces to a PRD requirement. -->

### AC-1.1.1 (R2)

- **Given** a caller with no account and no credentials
- **When** they send `POST /api/links` with a well-formed `http`/`https` URL and no `Authorization` header
- **Then** the response is `201 Created` with a JSON body containing a short `code` and `shortUrl`, and no authentication challenge (`401`/`403`) is ever issued

### AC-1.1.2 (R3)

- **Given** the same creation request
- **When** it is submitted with no account identifier, email, or login/session token anywhere in the request
- **Then** the link is still created (`201`) and the response contains no account or session identifier, confirming creation succeeded without any identity step

### AC-1.1.3 (R4)

- **Given** a short link created for a destination URL `X`
- **When** a client sends `GET /{code}` for that link's code
- **Then** the response is `301` with a `Location` header equal to `X` unchanged, and no other part of the destination is altered

### AC-1.1.4 (R7)

- **Given** a link created with no expiry specified
- **When** the code is resolved immediately after creation and again after some elapsed time
- **Then** both requests return `301` to the same destination, i.e. the link keeps resolving and does not silently expire

### AC-1.1.5 (R4)

- **Given** a short code that was never created (or no longer exists)
- **When** a client sends `GET /{code}` for that code
- **Then** the response is a uniform `404`, never a redirect to a fabricated or wrong destination

## Design / UX note

No dedicated UI in this slice; the demo surface is HTTP (curl / test harness). Server shape, route table, and the `links` schema come from the design doc's Proposed approach items 1, 2, 5 and the Data & API sketch (`04-design-doc.md:68-98`, `04-design-doc.md:202-231`). Web UX arrives in story-1.3.

## Notes

- One Bun process, hand-rolled router over `Bun.serve`, no HTTP framework and zero third-party packages on the request path (`04-design-doc.md:68-71`, ADR-0008).
- Persistence is `bun:sqlite`, WAL mode, one `links` table plus a numbered-migration runner applied at boot; migration `0001_links.sql` is the schema in `04-design-doc.md:202-219`.
- Codes are 7-char base58 (no `0OIl`) from a CSPRNG; collision handling is a bounded retry on the primary-key insert; same URL twice yields different codes on purpose (`04-design-doc.md:87-89`, ADR-0004).
- Redirect is `301` with `Location` (stored URL), `Cache-Control: public, max-age=86400`, `Referrer-Policy: no-referrer`; unknown code returns a uniform `404` (`04-design-doc.md:91-98`, ADR-0005).
- Default no expiry (R7): a link created here keeps resolving; opt-in expiry and the 410-expired path are story-1.4. Full R8 validation is story-1.2 (this slice assumes a well-formed http/https URL).
- Config via env from the start: `PORT`, `BASE_URL`, `DATABASE_PATH` (`04-design-doc.md:114-116`); no hardcoded values.
- Size L, not split: create and redirect are the minimal complete path (a create endpoint whose codes resolve to nothing, or a resolver with no way to make data, is not demoable), and both need the same one-time bootstrap. Validation, web UI, and expiry are split out as 1.2/1.3/1.4 to keep this at L.
