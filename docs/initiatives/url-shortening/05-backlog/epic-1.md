---
initiative: "url-shortening"
stage: 5-backlog
status: draft
authors: ["5-decompose"]
date: "2026-07-09"
sources: ["02-prd.md", "04-design-doc.md"]
---

# Epic 1: Anonymous creation and faithful redirect

**Board issue:** https://github.com/jmanuelrosa/shrnk/issues/7

## Goal

Deliver the foundational paste-to-short flow that O1/KR1.1 (short links created, web + API, resolved at least once, `02-prd.md:27`) measures: a caller or a visitor can turn a long URL into a working short link with no account, and any client that opens that short link is redirected to the exact destination. This is the base every other bet depends on; nothing ships until it exists (`02-prd.md:15`).

## PRD requirement coverage

- **R1** (`02-prd.md:56`): web page creation without signing in.
- **R2** (`02-prd.md:57`): public no-auth API creation endpoint.
- **R3** (`02-prd.md:58`): never requires account, email, or login.
- **R4** (`02-prd.md:59`): redirect to the original URL unchanged except standard canonicalization.
- **R7** (`02-prd.md:62`): links keep resolving, no silent expiry, opt-in expiry stated at creation.
- **R8** (`02-prd.md:63`): accept only http/https, reject everything else with a clear error.

## Stories (ordered)

1. [story-1.1.md](story-1.1.md) - API create + redirect walking skeleton (foundational) - L
2. [story-1.2.md](story-1.2.md) - URL validation and canonicalization - M
3. [story-1.3.md](story-1.3.md) - Web creation page with no-JS fallback - M
4. [story-1.4.md](story-1.4.md) - Opt-in expiry and durability semantics - S
