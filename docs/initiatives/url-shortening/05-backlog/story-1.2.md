---
initiative: "url-shortening"
stage: 5-backlog
status: draft
authors: ["5-decompose", "ac-writer"]
date: "2026-07-09"
sources: ["02-prd.md", "04-design-doc.md"]
---

# Story 1.2: URL validation and canonicalization

<!-- A vertical slice: cuts through every layer end-to-end and is demoable on its own. If it only touches one layer, it is a task inside some other story, not a story. -->

| Field | Value |
|---|---|
| Epic | epic-1.md |
| PRD requirements | R8, R4 |
| Size hint | M |
| Depends on | story-1.1.md |
| Board issue | https://github.com/jmanuelrosa/shrnk/issues/12 |

## User story

As a caller submitting a URL, I want unsupported or malformed URLs refused with a clear error and accepted URLs stored in one canonical form, so that a short link can never fail to redirect or execute code in a clicker's browser, and the destination is preserved unchanged beyond standard canonicalization.

## Acceptance criteria

<!-- Filled by ac-writer. Every AC has an id and traces to a PRD requirement. -->

### AC-1.2.1 (R8)

- **Given** a submitted URL using a scheme other than `http`/`https` (e.g. `javascript:`, `data:`, `ftp:`, `mailto:`)
- **When** it is POSTed to the creation endpoint
- **Then** the response is `400` with a structured `{"error","reason"}` body, and no link record is created (a subsequent lookup for any code in the response, if any, finds nothing)

### AC-1.2.2 (R8)

- **Given** a submitted value that is not a valid URL at all (malformed input)
- **When** it is POSTed to the creation endpoint
- **Then** the response is `400` with a structured `{"error","reason"}` body, and no link is created

### AC-1.2.3 (R8)

- **Given** a well-formed `http` or `https` URL
- **When** it is POSTed to the creation endpoint
- **Then** the response is `201 Created` with a short code, confirming supported schemes are accepted

### AC-1.2.4 (R4)

- **Given** an accepted `http`/`https` URL containing an uppercase scheme, an uppercase host, and reserved characters that need percent-encoding
- **When** the link is created and then resolved via `GET /{code}`
- **Then** the `Location` header returned on redirect has a lowercased scheme and host and percent-encoded reserved characters, with every other part of the URL (path, query, fragment content) preserved as submitted

## Design / UX note

Error contract is the structured `400 {"error","reason"}` in the Data & API sketch (`04-design-doc.md:227`). Validation and canonicalization rules are Proposed approach item 6 (`04-design-doc.md:100-103`). No new UI; the web surfacing of these errors is story-1.3.

## Notes

- Parse with the WHATWG `URL` parser; accept only `http:` and `https:`; reject `javascript:`, `data:`, `ftp:`, `mailto:`, and malformed input with a structured 400 (R8, `04-design-doc.md:100-101`).
- Additional shape rules: max URL length (config `MAX_URL_LENGTH`, default 2048), reject userinfo (`user:pass@`), reject a destination host equal to the instance `BASE_URL` host (self-referential loop) (`04-design-doc.md:102`).
- Canonicalize per R4 once at creation (scheme/host lowercasing, percent-encoding of reserved characters); the canonical form is what is stored and later served verbatim (`04-design-doc.md:103`, `02-prd.md:59`).
- No link is created on any rejection (R8, `02-prd.md:80`).
