---
initiative: "url-shortening"
stage: 2-prd
status: draft
authors: ["@jmanuelrosa", "2-write-prd"]
date: "2026-07-09"
sources: ["00-brief.md", "01-research/summary.md"]
---

# PRD: URL shortening

## Context & problem

Every convenient way to shorten a link today makes the creator and everyone who clicks accept tracking, ads, or the risk the link quietly rots (see [00-brief.md](00-brief.md)).
shrnk's foundational flow, paste a long URL and get a short one, is the base every strategy bet depends on: nothing ships until it exists.

Research ([01-research/summary.md](01-research/summary.md)) confirms no Gate 0 kill criterion fired but sharpens the picture: the demand pull is quiet (long-URL pain reads as a tolerated chore, not a crisis), and the differentiated gap is narrow because a non-tracking self-hosted shortener already exists (Chhoto, 900 stars).
The winnable wedge is not novelty but a trusted, polished, provably non-tracking shortener that serves both the no-signup prosumer and the self-hosting homelabber under one brand.
The evidence skews to Hacker News because the brief's own segments (Reddit, Mastodon) could not be sampled, so several assumptions remain open questions below rather than settled facts.

## Goals & success metrics

<!-- Metrics mirror the O1/O2 key results in docs/strategy/okrs.md, which this initiative is the engine for. Baselines are taken verbatim. KR1.2 (anonymous activation rate) is deliberately not tracked here: this initiative's flow is anonymous-only (Non-goal 5), so the metric is 100% by construction and belongs to a later initiative that adds optional accounts. -->

| Metric | Definition | Baseline | Target |
|---|---|---|---|
| Short links created (O1/KR1.1) | Total short links created (web + API) that are resolved at least once, by end of 2026-Q3. The "resolved" qualifier excludes machine-generated links that are never followed; it uses only the aggregate per-link hit count R5 permits, never clicker identity. | 0 | 1000 |
| Self-hosted instances (O2/KR2.1) | Distinct self-hosted instances running, estimated by a privacy-respecting proxy (opt-in aggregate check-in or de-duplicated release downloads). Directional until a method that neither violates R5 nor counts CI/bot downloads is chosen (Open Question #5). | 0 | 200 |
| No-clicker-tracking verified (O2/KR2.2) | Automated non-tracking test suite green AND one published audit by a party independent of the shrnk maintainers. | None (not yet verified) | Yes |

## Non-goals

<!-- These carry the strategy's Non-bets forward and fence the foundational scope. -->

1. **Per-clicker analytics or tracking dashboards.** No geolocation, device/browser fingerprinting, or any per-click identity. Aggregate, non-identifying counts are the only permitted form of usage data (strategy Non-bet 1).
2. **Ad-supported or click-data-monetization model.** shrnk never injects ads into links and never sells or brokers click data (strategy Non-bet 2).
3. **Team or SaaS platform features.** No workspaces, SSO, seats, roles, or multi-tenant admin in this initiative (strategy Non-bet 3).
4. **Custom vanity domains and user-chosen aliases.** The foundational paste-to-short flow ships first; branded domains and custom aliases are out of scope here.
5. **User accounts and a link-management dashboard.** Optional lightweight accounts may come later; the foundational flow is anonymous only.

## Target users

<!-- Both segments are evidenced in 01-research/ and named primary in the strategy. The strategy's third "watch" segment (small privacy-oriented orgs) is not evidenced in research and is deliberately excluded from this initiative. -->

1. **Privacy-conscious individuals & prosumers.** People who run ad-blockers, use Firefox/Brave/Mastodon, and post links publicly.
   Research verdict: refusal of mainstream shorteners is **supported with a caveat** (medium confidence, treated as the lower-confidence segment pending validation): the evidence leans toward not wanting to *be tracked as a clicker* more than creators *refusing to make* bit.ly links, which is the exact claim. Since the *creator* is the one who picks the tool and creator-side refusal is unproven (Open Question #2), this segment's primary status is provisional until the smoke test settles it (see Dependencies & risks).
2. **Self-hosters & indie developers** (the r/selfhosted / homelab crowd) who want a shortener they run and audit.
   Research verdict: **supported** (medium-high confidence) via a thriving self-hosted ecosystem, with the load-bearing caveat that this same fact means the segment is already served, so shrnk's edge must be provable non-tracking plus no-signup, not self-hostability alone.

Excluded this cycle: **small privacy-oriented organizations** (the strategy's watch segment). No research evidence and it brushes against Non-goal 3; revisit in a later initiative.

## Requirements

<!-- Numbered, each testable from the sentence alone, no implementation detail. -->

- **R1**: From the shrnk web page a user can submit a long URL and receive a working short link without signing in.
- **R2**: A caller can create a short link by sending a long URL to a public HTTP API endpoint that requires no authentication credentials.
- **R3**: Creating a link never requires an account, email, or login at any point in the default flow.
- **R4**: Requesting a short link redirects the client to the original URL that was submitted, unchanged except for standard URL canonicalization (scheme and host lowercasing, percent-encoding of reserved characters); no other modification of the destination is permitted.
- **R5**: On both creation and redirect, the service, including any reverse proxy, load balancer, CDN, or host-level logging in the documented deployment, stores no data that identifies or fingerprints the person clicking: no stored client IP, no tracking cookies, no device or browser fingerprint, and no per-click referrer tied to a clicker. Only aggregate, non-identifying counts may be recorded. The guarantee covers the full documented deployment surface, not only application-level storage.
- **R6**: The full service can be deployed and run by a third party from published, open-source artifacts, with no dependency on a shrnk-operated backend.
- **R7**: Once created, a short link keeps resolving to its destination and never silently expires or changes. The default is no expiry; any expiry is opt-in and stated to the creator at creation time. This durability is scoped to the hosting instance's uptime: shrnk guarantees a link will not silently rot within a running instance, but a self-hosted operator who shuts down their instance ends their own links (see User flows and Dependencies & risks).
- **R8**: The service accepts only `http` and `https` URLs and rejects everything else (including `javascript:`, `data:`, `ftp:`, `mailto:`, and malformed input) with a clear error, and never creates a link that would fail to redirect or execute code in the clicker's browser.
- **R9**: The non-tracking guarantee in R5 is covered by an automated test suite that fails if the application collects clicker-identifying data. The suite is necessary but not sufficient evidence: it does not by itself prove absence of tracking across the full deployment surface, which is why KR2.2 also requires an independent published audit.

## User flows

**Happy path (web, R1/R3/R4):**
1. User opens the shrnk page and pastes a long URL.
2. Service validates the URL (R8) and creates a short link with no identity input required (R3).
3. User sees the short link and copies it.
4. A recipient opens the short link and is redirected to the original destination (R4) with no cookie set or clicker data stored (R5).

**Happy path (API, R2):**
1. Caller sends the long URL to the public API endpoint with no credentials.
2. Service validates and returns the short link.
3. Redirect behaves identically to the web-created link (R4, R5).

**Failure paths:**
- Malformed or unsupported-scheme URL: creation is refused with a clear error and no link is created (R8).
- Unknown short code on redirect: the client gets a clear not-found response, not a silent failure or a wrong destination.
- Self-hosted instance offline: only that operator's links are affected; there is no shrnk-operated fallback by design (R6).

## Open questions

| # | Question | Owner | Status |
|---|---|---|---|
| 1 | The primary segments (r/selfhosted, r/privacy, Mastodon) were never sampled in research (Reddit was inaccessible to the tooling); sentiment is extrapolated from Hacker News. Re-sample before treating demand as validated. | @jmanuelrosa | open |
| 2 | No direct evidence that link *creators* (as opposed to clickers) refuse mainstream shorteners on principle; segment-1 adoption rests on the least-supported assumption. The smoke test settles it. | @jmanuelrosa | open |
| 3 | Differentiation is narrow: Chhoto URL already ships a non-tracking self-hosted shortener (900 stars). Is "provably non-tracking + no-signup + dual-segment + polished" a defensible wedge, and how is "provable" demonstrated to a user? | @jmanuelrosa | open |
| 4 | KR1.1's 1000 target is inherited from O1/KR1.1 in okrs.md; the PRD does not independently justify the threshold, and the "resolved at least once" qualifier still permits scripted single-fetch inflation. Confirm the threshold basis and whether the OKR definition should adopt the resolution qualifier. | @jmanuelrosa | open |
| 5 | KR2.1 instance count needs a measurement method that neither violates R5 (no phoning home with identity) nor counts CI/bot downloads as installs; the 200 target is directional until one is chosen. | @jmanuelrosa | open |

Resolved during the Stage 3 red-team revision (2026-07-09):

| Was | Decision |
|---|---|
| Anonymous activation baseline | KR1.2 pulled from this initiative (anonymous-only flow makes it 100% by construction); it belongs to a later accounts initiative. |
| Smoke-test timing | Runs *before* build authorization, as a demand gate (see Dependencies & risks). |
| Abuse controls | A minimum abuse posture must exist before the hosted endpoint (R2) ships: only non-identifying, aggregate signals permitted by R5 (e.g. global rate limits, destination allow/deny lists, scanning of destination content); no per-creator or per-clicker identity stored. Stage 4 designs the specifics. |
| Link durability | No expiry by default; any expiry opt-in and stated at creation; durability scoped to instance uptime (R7). |

## Dependencies & risks

**Build sequencing (gate):**
- The brief's landing-page smoke test runs *before* foundational build is authorized, and its kill criteria (below) are a hard gate: if the smoke test fails, this initiative is killed before build cost is sunk.
- A minimum abuse posture (non-identifying, aggregate-only controls compatible with R5) must be defined before the hosted no-auth endpoint (R2) ships. Stage 4 designs the specifics; the endpoint does not launch without it.

**Dependencies:**
- Foundational and greenfield: shrnk has no product yet, and this initiative is the base every other bet depends on. No upstream team or system dependency.
- Measurement for KR1.1 and KR2.1 must exist at launch (resolved-link counts, an instance-count proxy) and must not violate R5.

**Risks** (carrying the brief's three kill criteria forward so none is dropped):
- **Demand (likelihood medium, impact high).** Evidence shows quiet demand and a solved-enough chore; the segment may not switch tools. Mitigation: the brief's Kill criterion 1 as a pre-build demand gate (fewer than 50 email signups AND fewer than 25 repo watchers across the smoke-test posts in 2 weeks kills it).
- **Sentiment (medium, medium).** The brief's Kill criterion 2: a majority of substantive replies saying an existing tool already solves this. Mitigation: smoke-test reply sentiment; re-sample Reddit and Mastodon (Open Question #1).
- **Differentiation (medium, medium).** The brief's Kill criterion 3 was narrowly not triggered: Chhoto and Kutt occupy adjacent ground. Mitigation: win on trust, polish, dual-segment reach, and provability, not on being first (Open Question #3).
- **Abuse (medium, high).** Anonymous plus non-tracking (R2, R3, R5) removes standard abuse levers; an open hosted instance could become a spam or malware relay. Mitigation: the minimum abuse posture gate above; specifics tracked as a stage-4 design item.
- **Per-instance link rot (low, medium).** R7's anti-rot guarantee is scoped to instance uptime, so a self-hoster who shuts down their instance rots their own links. This is inherent to the self-hosting model (R6) and is stated honestly rather than papered over.

## Red-team status

<!-- Filled after /3-red-team runs. -->

| Field | Value |
|---|---|
| Report | [03-red-team-report.md](03-red-team-report.md) |
| Blockers raised / resolved | 4 raised / 4 addressed. B1: KR1.2 pulled from this initiative. B2: KR1.1 tightened to "resolved at least once," 1000 threshold basis flagged as Open Question #4. B3: R7 rescoped to per-instance uptime with a no-expiry default. B4: R5 scoped to the full deployment surface, R9 reframed as necessary-not-sufficient, KR2.2 audit independence required. |
| Concerns / note | C5: segment-1 status made provisional pending the smoke test. C6: minimum abuse posture set as a gate before R2 ships. C7: smoke test sequenced before build authorization. N8: R8 restricted to http/https, R4 normalization defined, KR2.1 method flagged as Open Question #5. |
| Revision date | 2026-07-09 |
