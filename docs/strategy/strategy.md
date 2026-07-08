---
stage: strategy
status: draft
authors: ["@jmanuelrosa", "setup-strategy"]
date: "2026-07-08"
sources: []
---

# Product strategy

<!-- Written once by /setup-strategy from the human interview, revised through strategy PRs. Every Gate 0 brief is checked against this document by the strategy-checker agent; vagueness here becomes noise there. -->

## Vision

shrnk gives individuals a link they can trust: paste a long URL, get a short one that is fast, private, and won't rot or spy on the people who click it. Where mainstream shorteners are ad-laden, opaque about tracking, or quietly monetize click data, shrnk is a minimal, self-hostable shortener where the person who created the link controls what happens to it and what data is (and isn't) collected.

## Bets

<!-- 3 to 5. Each bet is a directional wager the team is funding this cycle, with the OKR it serves. -->

### Bet 1: Privacy by default

- **Wager**: Making zero-tracking the default (no cookies, no click fingerprinting, no selling click data) is what wins the segment mainstream shorteners ignore.
- **Why we believe it**: Growing distrust of ad-tech and consent-era regulation mean a provably non-tracking shortener is a real differentiator, not a nice-to-have.
- **Serves OKR**: O2 / KR2.2

### Bet 2: Self-hostable & open

- **Wager**: Shipping shrnk as a single, easy-to-run instance (container/binary) is the strongest possible trust signal and the growth engine for the privacy-conscious.
- **Why we believe it**: For this segment, "I can run it myself and audit it" beats any marketing claim; self-hosting converts skeptics into advocates.
- **Serves OKR**: O2 / KR2.1

### Bet 3: Frictionless, anonymous link creation

- **Wager**: No signup required to create a link maximizes activation while staying true to the privacy stance.
- **Why we believe it**: Account walls kill casual use, and "anonymous by default" is coherent with a product whose whole pitch is "we don't collect your data."
- **Serves OKR**: O1 / KR1.2

### Bet 4: Links that don't rot

- **Wager**: Guaranteeing links don't silently expire or break spells out the "trust" half of the vision as its own commitment.
- **Why we believe it**: Link rot is the quiet failure that erodes trust in every shortener; a durability guarantee is cheap to state and on-message for a product built on trust.
- **Serves OKR**: O1 / KR1.1

## Non-bets

<!-- Explicit: attractive things we are NOT doing and why. This section kills briefs at Gate 0; make it sharp. -->

1. **Per-clicker analytics / tracking dashboards.** This is the single most-requested shortener feature and an obvious monetization path, but geolocating, fingerprinting, or profiling the people who click a link is the exact surveillance behavior shrnk exists to reject. Aggregate, anonymous counts are fine; anything that identifies a clicker is out.
2. **Ad-supported or data-monetization business model.** It's the default shortener business model (bit.ly et al.), tempting because it's proven, but selling or brokering click data destroys the trust that is the entire wager. If shrnk ever charges, it charges the link creator, never the clicker's data.
3. **Heavy account/SaaS platform features (team workspaces, SSO, seats, roles).** Attractive for retention and B2B revenue, but every account feature adds data collection and friction that fights Bet 3 (anonymous, frictionless). Optional lightweight accounts for link management may be fine later; a full multi-tenant SaaS platform is not this product.

## Target users

<!-- The segments the bets serve, named precisely. Segments come from the human; the interview never assumes one. -->

1. **Privacy-conscious individuals / prosumers** *(primary)*. People who already run ad-blockers, use Firefox/Brave or Mastodon, and on principle won't paste links through bit.ly. They post links publicly (social, forums, newsletters) and don't want to expose clickers to tracking. Served by Bets 1 and 3.
2. **Self-hosters & indie developers (the r/selfhosted / homelab crowd)** *(primary)*. People comfortable running a container or binary who want a shortener they fully control and can audit. The engine for Bet 2.
3. **Small privacy-oriented organizations** (open-source projects, nonprofits, activist groups, independent newsletters) that shorten links for an audience they don't want to surveil. *Watch segment only* - fuzzier and brushes against non-bet #3; not a primary target this cycle.
