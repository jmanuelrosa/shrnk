---
initiative: "url-shortening"
stage: 5-backlog
status: draft
authors: ["5-decompose"]
date: "2026-07-09"
sources: ["02-prd.md", "04-design-doc.md"]
---

# Epic 4: Abuse posture (hosted R2 launch gate)

**Board issue:** https://github.com/jmanuelrosa/shrnk/issues/10

## Goal

Stand up the minimum abuse posture the PRD makes a hard gate before the hosted no-auth API (R2) ships (`02-prd.md:100`, `02-prd.md:107`). Every control is aggregate and non-identifying, matching the red-team resolution that only R5-compatible signals are permitted (`02-prd.md:100`): no per-creator or per-clicker identity is ever stored. This epic serves O1/KR1.1 by letting R2 launch safely rather than delivering a new creation capability.

## PRD requirement coverage

- **R2** (`02-prd.md:57`): the public no-auth API endpoint whose safe launch this posture gates.
- **R5** (`02-prd.md:60`): the aggregate-only, non-identifying constraint every control here must honor.
- **R8** (`02-prd.md:63`): rejecting destinations that would relay malicious content, with a clear error, extends R8's validation intent to known-bad destinations.
- **R7** (`02-prd.md:62`): resolves are never rate limited and the freeze switch keeps redirects alive during an incident, honoring link durability.

## Stories (ordered)

1. [story-4.1.md](story-4.1.md) - Global creation rate limit + freeze switch - M
2. [story-4.2.md](story-4.2.md) - Destination deny/allow lists + feed refresh - M
3. [story-4.3.md](story-4.3.md) - Admin takedown CLI, 410 disabled links, API enable gate - M
