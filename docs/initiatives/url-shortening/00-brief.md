---
initiative: "url-shortening"
stage: 0-brief
status: draft
authors: ["@jmanuelrosa", "0-refine-idea"]
date: "2026-07-09"
sources: []
---

# Opportunity brief: URL shortening

## Problem statement

Long URLs are unwieldy to share: they wrap and break in messages, look untrustworthy, and can't be typed or read aloud. But every convenient way to fix that today makes the link creator and everyone who clicks accept tracking, ads, or the risk the link quietly rots. Someone who just wants a short, shareable link has no option that respects both them and their audience.

## Who has it

**Primary (two segments):**

1. **Privacy-conscious individuals & prosumers** who run ad-blockers, use Firefox/Brave/Mastodon, and post links publicly (social, forums, newsletters). On principle they won't route links through bit.ly and don't want to expose the people who click to tracking.
2. **Self-hosters & indie developers** (the r/selfhosted / homelab crowd) who want a shortener they fully control and can audit.

Both segments create links frequently and both are named primary in the product strategy.

**Size:** assumption, unsized. No sourced market number exists on disk, and the hard rules forbid inventing one. Stage 1 sizing converts this to a bounded estimate (e.g. community sizes like r/selfhosted are cited only if a source is found, never assumed).

## Evidence

<!-- All-assumption brief: acknowledged "assumption, untested" by the owner at Gate 0. Stage 1 research converts these to sourced evidence or kills them. -->

This is an **all-assumption, untested** brief. No item below is yet backed by an observed, sourced signal; Stage 1 (competitive, user-evidence, sizing) is what converts them.

| # | Item | Label | Source |
|---|---|---|---|
| 1 | Sharing long URLs is a real, frequent pain for the target segments | assumption, untested | none yet -> Stage 1 user-evidence |
| 2 | Privacy-conscious users actively refuse mainstream shorteners (bit.ly/tinyurl) on principle | assumption, untested | none yet -> Stage 1 user-evidence |
| 3 | Self-hosters want a shortener they can run and audit themselves | assumption, untested | none yet -> Stage 1 competitive + user-evidence |

## Why now

Two reasons converge:

1. **Foundational.** shrnk has no product yet. The paste-a-URL-get-a-short-link flow is the base every strategy bet (privacy by default, self-hostable, anonymous creation, no link rot) depends on; nothing ships until it exists.
2. **Climate.** Consent-era regulation and the post-third-party-cookie erosion of trust in ad-tech mean a shortener that provably doesn't track lands as a real differentiator right now, not a someday-nice-to-have.

## Cheapest possible test

A **landing-page smoke test**, before any product build:

- **Build:** a single landing page stating the pitch (privacy by default, self-hostable, no signup) with an email capture and a "watch the repo" CTA. No product behind it.
- **Distribute:** one post each to r/selfhosted and a privacy-focused Mastodon instance.
- **Window:** 2 weeks.
- **Killing result:** negligible interest (near-zero signups, repo watchers, and positive replies) means the segment doesn't care enough to pursue. Concrete thresholds in Kill criteria below.

## Strategy alignment

<!-- Filled verbatim by the strategy-checker agent. Do not soften or summarize its verdict. -->

> VERDICT: aligned with Bet 3 (Frictionless, anonymous link creation)
> OKR: serves O1/KR1.1 and O1/KR1.2
> RECOMMENDATION: proceed
> REASONING: The brief's core deliverable, "the paste-a-URL-get-a-short-link flow," is the exact behavior of Bet 3, whose wager is that "No signup required to create a link maximizes activation while staying true to the privacy stance" and which serves O1/KR1.2 (anonymous activation rate). It is also the direct engine for O1/KR1.1 ("Total short links created (web + API)," baseline 0, target 1000), since no links exist until this ships. As the brief states, this flow is "the base every strategy bet (privacy by default, self-hostable, anonymous creation, no link rot) depends on," so it equally underpins Bets 1, 2, and 4; I anchor the verdict to Bet 3 because anonymous link creation is the literal action described, and note the multi-bet claim as a named tension rather than a defect. No non-bet collision: the brief explicitly requires "no signup" and proposes no per-clicker analytics (Non-bet 1), no data-monetization model (Non-bet 2), and no team/SSO/workspace features (Non-bet 3). Both named segments, "Privacy-conscious individuals & prosumers" and "Self-hosters & indie developers," match the two primary target users in the strategy, and the smoke test carries concrete kill criteria, so this is a foundational, on-strategy proceed.

## Kill criteria

We kill this if **any** of the following holds:

1. **Demand:** fewer than 50 email signups AND fewer than 25 repo watchers across both posts within the 2-week smoke-test window.
2. **Sentiment:** a majority of substantive replies say an existing tool already solves this for them.
3. **Gap:** Stage 1 competitive research finds a maintained, popular, self-hostable, provably-non-tracking shortener already serving the segment (i.e. no differentiated gap to win).

## Gate 0 decision

| Field | Value |
|---|---|
| Decision | PENDING (proceed / kill) |
| Decided by |  |
| Date |  |
| Reason |  |
