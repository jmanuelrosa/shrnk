---
initiative: "url-shortening"
stage: 5-backlog
status: draft
authors: ["5-decompose", "ac-writer"]
date: "2026-07-09"
sources: ["02-prd.md", "04-design-doc.md"]
---

# Story 1.3: Web creation page with no-JS fallback

<!-- A vertical slice: cuts through every layer end-to-end and is demoable on its own. If it only touches one layer, it is a task inside some other story, not a story. -->

| Field | Value |
|---|---|
| Epic | epic-1.md |
| PRD requirements | R1, R3, R8 |
| Size hint | M |
| Depends on | story-1.1.md, story-1.2.md |
| Board issue | https://github.com/jmanuelrosa/shrnk/issues/13 |

## User story

As a visitor with no account, I want to paste a long URL on the shrnk page, submit it, and copy the short link that appears (with clear errors when the URL is rejected), so that I can shorten a link from a browser, even with JavaScript disabled.

## Acceptance criteria

<!-- Filled by ac-writer. Every AC has an id and traces to a PRD requirement. -->

### AC-1.3.1 (R1)

- **Given** a visitor with JavaScript enabled on the shrnk web page, no account
- **When** they paste a long `http`/`https` URL into the form and submit it
- **Then** the page renders a success state showing the resulting short link as copyable text, without navigating away from the page

### AC-1.3.2 (R1)

- **Given** a visitor with JavaScript disabled
- **When** they submit the same form as a standard HTML form POST (`Accept: text/html`) to the creation endpoint
- **Then** the server returns `200` with a server-rendered HTML result page displaying the short link, proving the flow completes without JavaScript

### AC-1.3.3 (R3)

- **Given** the web creation page, in either the JS or no-JS flow
- **When** a visitor uses it end to end to create a short link
- **Then** no account, email, or login field is ever presented, and creation succeeds (short link shown) without one being provided

### AC-1.3.4 (R8)

- **Given** a visitor submits a URL the service rejects under R8 (e.g. a `javascript:` scheme or malformed input)
- **When** the form is submitted, in either the JS (`fetch`) or no-JS (form POST) path
- **Then** the page shows a clear, human-readable error state describing the rejection, and no short link is displayed or produced

## Design / UX note

One Astro page in fully-prerendered (static) mode: paste field, submit, copy-the-short-link success state, and error states for the rejections from story-1.2 (`04-design-doc.md:81-85`). "Polished" is the wedge, so this is where design iteration lands (`04-design-doc.md:296`). No mockup exists yet; the design-doc UI section is the reference until one is produced.

## Notes

- Astro is a build-time tool only; the built static assets are served by the Bun server. No SSR adapter is used (`04-design-doc.md:81-84`, ADR-0003).
- Progressive enhancement: form submits via `fetch` to `POST /api/links`; with JS disabled, the same endpoint content-negotiates `Accept: text/html` form posts and returns a minimal server-rendered HTML result page, so R1 works without JavaScript (the privacy segment disproportionately runs blockers, `04-design-doc.md:85`).
- No account, email, or login at any point (R3, `02-prd.md:58`); the page sets no cookie (the no-cookie guarantee is enforced and tested in story-2.1).
- Result and error pages are context-escaped and ship the strict CSP from the design (`04-design-doc.md:254`).
