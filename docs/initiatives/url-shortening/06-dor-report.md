---
initiative: "url-shortening"
stage: 6-dor-report
status: draft
authors: ["@jmanuelrosa", "6-gate-check"]
date: "2026-07-09"
sources: ["05-backlog/", "02-prd.md", "04-design-doc.md"]
---

# Definition of Ready report: URL shortening

Every story in `05-backlog/` was checked against all six items of the DoR checklist, cross-referencing `02-prd.md` (R# existence, open-question owners), `04-design-doc.md` (every cited section and line reference resolved and verified), and the backlog itself (dependency graph).

## Per-story results

| Story | Verdict | Checklist items |
|---|---|---|
| [story-1.1.md](05-backlog/story-1.1.md) | **PASS** | 6/6 checked |
| [story-1.2.md](05-backlog/story-1.2.md) | **PASS** | 6/6 checked |
| [story-1.3.md](05-backlog/story-1.3.md) | **PASS** | 6/6 checked |
| [story-1.4.md](05-backlog/story-1.4.md) | **PASS** | 6/6 checked |
| [story-2.1.md](05-backlog/story-2.1.md) | **PASS** | 6/6 checked |
| [story-2.2.md](05-backlog/story-2.2.md) | **PASS** | 6/6 checked |
| [story-3.1.md](05-backlog/story-3.1.md) | **PASS** | 6/6 checked |
| [story-4.1.md](05-backlog/story-4.1.md) | **PASS** | 6/6 checked |
| [story-4.2.md](05-backlog/story-4.2.md) | **PASS** | 6/6 checked |
| [story-4.3.md](05-backlog/story-4.3.md) | **PASS** | 6/6 checked |

## Evidence per checklist item

**ACs present & testable.** All 10 stories carry Given/When/Then blocks with AC ids (44 ACs total). Every Then asserts an observable: an HTTP status and header (`201`, `301` + `Location`, `404`, `410`, `429` + `Retry-After`, `503`), a response body shape (`{"error","reason"}`, `"expiresAt": null`), a database column state (`expires_at` NULL, only `hit_count` changed, only `disabled_at`/`disabled_reason` changed), a CI build failure condition (AC-2.1.3/4/5, AC-3.1.4), or a rendered page state (AC-1.3.1-4, AC-2.2.3). No AC reduces to an untestable "works correctly".

**PRD traceability.** Every story's PRD-requirements field and every AC tag references an R# that exists in `02-prd.md` (R1-R9, lines 56-64). All 44 AC tags draw from the owning story's declared requirement set. Story-4.3's R2 tracing runs through the PRD's abuse-posture launch gate for R2 (`02-prd.md:100`, `02-prd.md:106-107`), which is explicit PRD text. Epic-level coverage: R1-R9 are all covered by at least one story; no requirement is orphaned. All cited PRD line numbers were resolved against the file and are accurate.

**Dependencies flagged.** All 10 Depends-on fields are filled; story-1.1 correctly declares `none`. The full edge set (1.2→1.1; 1.3→1.1,1.2; 1.4→1.1; 2.1→1.1; 2.2→1.1,1.3; 3.1→1.1,2.1; 4.1→1.1; 4.2→1.1,1.2; 4.3→1.1) is a DAG rooted at story-1.1; no cycle exists.

**Design attached or argued N/A.** Every Design/UX note either points at specific design-doc sections with line references (all verified to resolve to the claimed content in `04-design-doc.md`) or states concretely why no UI exists for the slice (1.1, 2.1, 3.1, 4.1, 4.3: HTTP/CLI/artifact surfaces). Story-1.3 names the design-doc UI section as the reference and flags that a mockup does not exist yet, which is an explicit argued state, not a bare "N/A". No bare "N/A" found.

**No unowned open questions.** All 5 open questions in `02-prd.md` carry an owner (@jmanuelrosa) and a status. Questions touching backlog requirements (#3 provability wedge → stories 2.1/3.1; #4 KR1.1 measurement → story 2.2; #5 instance-count method → story 3.1) are all owned. None is unowned.

**Size hint present.** All stories carry S, M, or L. Every L (1.1, 2.1, 3.1) includes a why-not-split note (minimal demoable create+resolve path; guarantee and its proving suite inseparable; artifacts and their deployment-surface test inseparable).

## Verdict

**ALL PASS - ready for /7-push-to-board.**
