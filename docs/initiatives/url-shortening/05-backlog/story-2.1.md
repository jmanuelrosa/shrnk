---
initiative: "url-shortening"
stage: 5-backlog
status: draft
authors: ["5-decompose", "ac-writer"]
date: "2026-07-09"
sources: ["02-prd.md", "04-design-doc.md"]
---

# Story 2.1: Application non-tracking guarantee + R9 suite (schema, marker, header layers)

<!-- A vertical slice: cuts through every layer end-to-end and is demoable on its own. If it only touches one layer, it is a task inside some other story, not a story. -->

| Field | Value |
|---|---|
| Epic | epic-2.md |
| PRD requirements | R5, R9 |
| Size hint | L |
| Depends on | story-1.1.md |
| Board issue | https://github.com/jmanuelrosa/shrnk/issues/15 |

## User story

As a privacy-conscious clicker and a skeptical self-hoster, I want the service to store and log nothing that identifies me and to prove it with a test suite that fails the build on any regression, so that "provably non-tracking" is a checkable fact, not a promise.

## Acceptance criteria

<!-- Filled by ac-writer. Every AC has an id and traces to a PRD requirement. -->

### AC-2.1.1 (R5)

- **Given** a create request and a subsequent redirect request that both carry distinctive marker values in the client-IP header, `User-Agent`, `Referer`, and `Cookie`
- **When** the requests are processed by the server
- **Then** no response carries a `Set-Cookie` header, and none of the marker values appear anywhere in the SQLite database file, its WAL file, or the application logs

### AC-2.1.2 (R5)

- **Given** an existing link that receives a redirect request
- **When** the record is inspected after the resolve
- **Then** only its `hit_count` column has changed (incremented by exactly 1); no client IP, user agent, referrer, or per-hit timestamp column exists or is populated on that row

### AC-2.1.3 (R9)

- **Given** the R9 header-contract test in CI
- **When** it issues a redirect request against the running server
- **Then** the test fails the build unless the response carries both `Referrer-Policy: no-referrer` and `Cache-Control: public, max-age=86400`

### AC-2.1.4 (R9)

- **Given** the R9 schema-conformance test in CI
- **When** it introspects `sqlite_master` for the `links` table
- **Then** the test fails the build if the live column set differs from the documented allowlist (e.g. a new column such as `client_ip` or `last_resolved_at` is present)

### AC-2.1.5 (R9)

- **Given** the R9 black-box marker test in CI
- **When** it drives create and redirect through the real server with marker values in the IP header, `User-Agent`, `Referer`, and `Cookie`
- **Then** the test fails the build if any marker value is found in the database file, the WAL, or any log output, or if any response carries `Set-Cookie`

## Design / UX note

No user-facing UI. The deliverable is enforced runtime behavior plus the CI-blocking R9 test layers described in Proposed approach items 2 and 9 (`04-design-doc.md:73-79`, `04-design-doc.md:118-124`). The column allowlist is the schema in the Data & API sketch (`04-design-doc.md:202-221`).

## Notes

- Enforced behavior: no `Set-Cookie` anywhere; no client IP, user agent, referrer, or per-hit timestamp persisted or logged; the only write on the redirect path is the atomic `UPDATE links SET hit_count = hit_count + 1` (R5, `04-design-doc.md:76-79`). Even `last_resolved_at` is deliberately excluded.
- Redirect header contract enforced and tested: `Referrer-Policy: no-referrer` and the bounded `Cache-Control: public, max-age=86400` on every redirect (`04-design-doc.md:96`, `04-design-doc.md:123`).
- R9 suite layers in this slice (all CI-blocking):
  1. Schema conformance: introspect `sqlite_master`, assert the column set equals the allowlist constant; any new column fails CI until the allowlist changes (`04-design-doc.md:121`).
  2. Black-box marker test: drive create + redirect through the real server with marker values in the IP header, `User-Agent`, `Referer`, `Cookie`; byte-scan the SQLite file + WAL and all logs asserting no marker appears; assert no response carries `Set-Cookie` (`04-design-doc.md:122`).
  3. Header contract: assert `Referrer-Policy` and bounded `Cache-Control` on every redirect (`04-design-doc.md:123`).
- The fourth (deployment-surface) R9 layer needs the shipped compose + Caddy artifacts and lives in story-3.1; this slice is the application surface only. R9 is necessary, not sufficient, evidence (`02-prd.md:64`).
- Size L, not split: R5 is one cross-cutting guarantee; separating the enforced behavior from the test layers that prove it would let untested, tracking-free-by-luck code merge, which defeats the "provable" wedge (`01-research/summary.md:17`).
