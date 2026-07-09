---
initiative: "url-shortening"
stage: 1-research
status: final
authors: ["@jmanuelrosa", "1-research"]
date: "2026-07-09"
sources:
  - "01-research/competitive.md"
  - "01-research/user-evidence.md"
  - "01-research/sizing.md"
---

# Research summary: URL shortening

Synthesis of the three Stage 1 seats (competitive, user-evidence, sizing) for the PRD writer. Each finding carries a confidence level (high: multiple independent sources; medium: single decent source; low: inference or thin sourcing) and links to the detail file. Contradictions and evidence gaps are called out so the PRD writes honest Open Questions rather than filler.

**Headline for Gate 1:** No Gate 0 kill criterion is triggered by the evidence, but the differentiated gap is narrower and the demand pull is quieter than the brief assumed. shrnk's wedge is not "a non-tracking self-hosted shortener does not exist" (Chhoto already is one). It is "a *trusted, polished, provably*-non-tracking shortener that is both no-signup-hosted for prosumers **and** self-hostable for the homelab crowd, under one credible privacy brand," a combination no current player occupies.

---

## Competitive ([competitive.md](competitive.md))

1. **Kill criterion #3 is NOT triggered, but the winnable gap is narrow. (confidence: high)** No single tool is simultaneously maintained + popular + self-hostable + provably-non-tracking-by-default. The popular self-hosted leaders all track clickers by default as a headline feature (YOURLS 12,108 stars: referrer + geo; Shlink 5,142: geo/device/referrer, opt-in IP anonymization; Dub 23,948: attribution *is* the product). Star counts independently re-verified via the GitHub API on 2026-07-09.

2. **Kutt is the single strongest competitor to position against. (confidence: high on stats, medium on the privacy claim)** 10,958 stars, MIT, actively maintained (pushed 2026-07-05), anonymous creation, stated no-IP-tracking stance. Weaknesses shrnk can exploit: it still records per-link referrers/locations/devices, its no-tracking is *marketing rather than an enforced/provable default*, and it lost its primary domain (kutt.it, now moved to kutt.to), a trust wound. shrnk's differentiation vs. Kutt is "provably/by-design non-tracking + one trusted brand spanning hosted + self-host," not "we're private and they're not."

3. **The genuinely non-tracking self-hosted niche exists but is tiny and fragmented. (confidence: high; updated with verified stars)** Chhoto URL (Rust, explicit "count hits only, no user data" philosophy) is the closest match to shrnk's exact intent, and the GitHub API confirms it is small: **900 stars**. Its neighbors: Sink 6,896 stars (Cloudflare-only, ships an analytics dashboard by default) and bit 99 stars (negligible). Implication: shrnk cannot win on "a non-tracking shortener exists"; it must win on trust, polish, adoption, and dual-segment reach.

4. **Mainstream incumbents are retreating from the segment, widening the opening. (confidence: high)** Bitly now caps free at ~5 links/month, excludes short-link analytics on free, and injects interstitial ads on all free links (2025). TinyURL stays no-signup but logs IP/referrer/user-agent and ignores Do Not Track. Both fail the "don't expose the clicker" bar; the DIY baseline for the prosumer is often just posting the raw long URL to dodge the privacy tax.

5. **A privacy-branded hosted cluster proves demand but not defensibility. (confidence: medium; self-marketing only)** Sniplinks, URLVanish, FynLink, LOCK.PUB, l8.nu all market "no signup/ads/tracking," validating the whitespace, but none is self-hostable/auditable, all are small/unproven, and several add friction (mandatory passwords, 30-day expiry). None pairs a credible brand with a provable, self-hostable guarantee.

## User evidence ([user-evidence.md](user-evidence.md))

1. **Assumption 3 (self-hosters want to run/audit their own shortener): supported. (confidence: medium-high)** A thriving self-hosted-shortener ecosystem (Shlink "The definitive self-hosted URL shortener," plus YOURLS/Kutt/Polr/Dub) and HN users who explicitly frame "run it yourself" as how you audit and trust it. Load-bearing twist: this same evidence means the segment is *already served*, so shrnk's edge must be "provably non-tracking + no-signup + easier to run," not "self-hostable" alone.

2. **Assumption 2 (privacy users refuse mainstream shorteners on principle): supported, with a caveat. (confidence: medium)** Strongest signal is behavioral: a user built a FOSS service + browser extension solely to defeat shortener tracking ("to not get bothered with the short link services ... tracking me," HN 2019). Caveat that should shape target-user framing: most evidence is about not wanting to *be tracked as a clicker*, not creators *refusing to make* bit.ly links, which is the brief's exact claim.

3. **Assumption 1 (long-URL sharing is a real, frequent pain): mixed. (confidence: low-medium)** Concrete pains are named (SMS readability, typing on keyboard-less devices, spam-filter flagging) but only as asides by people already using shorteners. No organic "this frustrates me" complaint was found. Reads as a solved-enough chore, a weak product pull on its own; the smoke test's reply sentiment is the cheapest way to settle intensity.

4. **The evidence base skews to Hacker News, not the brief's named segments. (confidence: high that this is a structural limit)** Reddit was fully inaccessible to the tool (r/selfhosted and r/privacy could not be sampled or quoted) and Mastodon was not reached. HN over-indexes on people who solve this by building. Any segment-sentiment confidence here is really "confidence about HN, extrapolated," and must be re-run with a Reddit-capable method before being treated as settled.

## Sizing ([sizing.md](sizing.md))

1. **Bounded addressable-user estimate: ~0.42M (pessimistic) / ~1.68M (expected) / ~6.13M (optimistic) global users. (confidence: low overall; anchors medium-high, conversion rates low)** Frame is a bottom-up addressable-user funnel from sourced community/usage proxies, not dollar TAM (shrnk monetizes $0 by design). Every funnel figure is a cited number or a labeled assumption; arithmetic is shown step by step.

2. **Segment 1 (privacy-conscious individuals & prosumers) dominates, ~91% of the base. (confidence: medium on anchors, low on rates)** Anchored on Brave MAU 101M (high), Firefox ~140M (medium), Mastodon ~0.75M (medium), then narrowed by two low-confidence assumed rates. Yields ~0.43M / 1.70M / 5.96M.

3. **Segment 2 (self-hosters & indie developers): ~40K / ~163K / ~850K, with a hard demonstrated-demand floor. (confidence: medium; floor high)** Anchored on r/selfhosted 797K, r/homelab 1.0M, r/privacy 1.6M (medium, third-party aggregators since Reddit dropped official counts). The floor: 28,208 combined GitHub stars across YOURLS + Kutt + Shlink (high; re-verified 2026-07-09) as a conservative 1:1 proxy for developers who demonstrably want a self-hosted shortener.

4. **The result is driven by one low-confidence assumption. (confidence: high that this is the sensitivity driver)** The Segment-1 "prosumer / frequent public-link-sharer" fraction (assumed 3/6/12%) moves the estimate most; flexing it alone nearly doubles the base. The sourced browser anchor moves it far less (~26%). A reviewer should push hardest here.

5. **The dollar market is real but not shrnk's target. (confidence: low; vendor estimates diverge)** Paid URL-shortener market estimates span ~$150M to ~$2.0B (2024) depending on definition. Reported only as a signal that shortening demand and paid tooling are large; shrnk captures none of it.

---

## Contradictions

- **"Segment already served" vs. "differentiated gap remains."** User-evidence reads the thriving self-hosted ecosystem (Shlink et al.) as evidence the self-hoster is *already served*, leaning toward Gate 0 kill criterion #3. Competitive resolves the tension: the segment is served on *self-hostability* but not on *provable, default non-tracking* under a trusted, polished, dual-segment brand. Both agree the demand signal (a healthy ecosystem) doubles as the differentiation threat; they differ only in emphasis, not conclusion. The PRD should treat this as the central strategic tension, not a settled point.

- **Demand intensity: quiet vs. sizeable.** User-evidence finds the pull *quiet* (no organic long-URL complaints; nobody is screaming for this). Sizing finds the addressable population *large* (~1.68M base). These are not truly opposed: a large population with low per-user intensity. The PRD should not cite the sizing number as evidence of demand *intensity*; the smoke test is what settles intensity.

## Evidence gaps (turn these into owned Open Questions in the PRD)

1. **The brief's own segments were never sampled.** Reddit (r/selfhosted, r/privacy) was inaccessible to the tooling and Mastodon was not reached. All qualitative sentiment comes from Hacker News (a builder-skewed proxy). Re-run a Reddit/Mastodon-capable pass before treating segment sentiment as settled. **This is the single biggest gap.**

2. **Creator-side refusal is unproven.** Assumption 2 is supported from the *clicker/recipient* angle ("I don't want to be tracked"), not the *creator* angle the brief states ("I refuse to make bit.ly links"). No direct quote of a link creator refusing mainstream shorteners on principle was found.

3. **Long-URL pain intensity is unresolved.** Is it a pain people would switch tools for, or a tolerated chore? No organic complaint surfaced. The smoke test's reply sentiment is the cheapest way to settle it.

4. **Hosted privacy claims are unaudited.** URLVanish/Sniplinks/LinkShrink/FynLink/LOCK.PUB "no tracking" claims are self-marketing only; none independently verified. This matters for positioning ("provable" vs. "claimed"), not for kill criteria.

5. **"Tracking-free as a first-class mode" unconfirmed for the leaders.** YOURLS/Shlink track by default; whether a fully tracking-free configuration is a supported first-class mode vs. a hack was not verified from source. Sharpens how strongly shrnk can claim "the only one non-tracking *by default*."

## Citation spot-check

All findings surfaced above carry source URLs in their detail files; none was dropped for a missing or dead link. Load-bearing high-confidence numbers (GitHub stars and activity for YOURLS, Shlink, Kutt, Dub, Chhoto, Sink, bit) were independently re-verified against the GitHub API on 2026-07-09 and matched the detail files; the previously-"unknown" Chhoto (900), Sink (6,896), and bit (99) counts were filled and confirm the non-tracking niche is small. HN quotes were verified verbatim by the user-evidence seat for the 2019 thread; the 2024 thread returned inconsistent usernames across fetches and its quotes are attributed to "a commenter" (thread URL preserved for verification), so treat 2024-thread attributions as medium confidence.
