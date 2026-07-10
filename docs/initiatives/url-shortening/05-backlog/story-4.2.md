---
initiative: "url-shortening"
stage: 5-backlog
status: draft
authors: ["5-decompose", "ac-writer"]
date: "2026-07-09"
sources: ["02-prd.md", "04-design-doc.md"]
---

# Story 4.2: Destination deny/allow lists + feed refresh

<!-- A vertical slice: cuts through every layer end-to-end and is demoable on its own. If it only touches one layer, it is a task inside some other story, not a story. -->

| Field | Value |
|---|---|
| Epic | epic-4.md |
| PRD requirements | R2, R8, R5 |
| Size hint | M |
| Depends on | story-1.1.md, story-1.2.md |
| Board issue | https://github.com/jmanuelrosa/shrnk/issues/19 |

## User story

As an operator, I want creation refused when a destination matches a deny list (kept fresh from published feeds), so that the anonymous hosted endpoint is not an open relay for known malware or phishing, without ever fetching the submitted URL.

## Acceptance criteria

<!-- Filled by ac-writer. Every AC has an id and traces to a PRD requirement. -->

### AC-4.2.1 (R8)

- **Given** a destination URL that matches an entry in the configured deny list
- **When** a caller POSTs it to the creation endpoint
- **Then** the response is `400` with the structured `{"error","reason"}` error body, and no link is created

### AC-4.2.2 (R8)

- **Given** a destination URL that matches no deny-list entry
- **When** it is POSTed to the creation endpoint
- **Then** the link is created successfully (`201`)

### AC-4.2.3 (R5)

- **Given** a submitted destination that is checked against the deny/allow lists
- **When** the check runs
- **Then** it is evaluated only against the locally loaded/downloaded list data, with no live network fetch made to the submitted destination URL itself

### AC-4.2.4 (R2)

- **Given** the deny-list check is active on the public creation endpoint
- **When** a caller with no credentials submits a denied destination
- **Then** the request is still evaluated and refused (`400`) without the service requiring or introducing any authentication step

### AC-4.2.5 (R8)

- **Given** a destination that is added to the deny-list feed after a scheduled refresh
- **When** a caller subsequently submits that destination for creation
- **Then** the request is refused (`400`), reflecting the refreshed list

## Design / UX note

Extends the story-1.2 validation path with list checks at creation, from Proposed approach item 7 (`04-design-doc.md:109`). A denied destination returns the same structured `400` error contract as other rejections (`04-design-doc.md:227`).

## Notes

- File-based deny/allow lists loaded from config paths `DENYLIST_PATHS` / `ALLOWLIST_PATHS`, checked at creation; operators bring their own lists (`04-design-doc.md:109`, `04-design-doc.md:115`).
- The hosted instance subscribes to published feeds (URLhaus/OpenPhish-style) refreshed on a timer (`04-design-doc.md:109`).
- Checks run against downloaded lists only, never a live per-URL fetch: no SSRF surface, and no per-request network call that could process clicker/creator identity (R5/security, `04-design-doc.md:109`, `04-design-doc.md:256`).
- A denied destination creates no link and returns a clear error, extending R8's "reject with a clear error, never create a link that relays harm" intent to known-bad destinations (R8, `02-prd.md:63`).
