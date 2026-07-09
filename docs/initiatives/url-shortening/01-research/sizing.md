---
initiative: "url-shortening"
stage: 1-research
status: final
authors: ["@jmanuelrosa", "1-market-sizer"]
date: "2026-07-09"
sources:
  - "https://www.verifiedmarketresearch.com/product/url-shortening-services-market/"
  - "https://www.theinsightpartners.com/reports/url-shortener-market"
  - "https://www.marketsizeandtrends.com/report/url-shortener-software-market/"
  - "https://backlinko.com/ad-blockers-users"
  - "https://brave.com/blog/100m-mau/"
  - "https://xtendedview.com/firefox-statistics/"
  - "https://data.firefox.com/dashboard/user-activity"
  - "https://expandedramblings.com/index.php/mastodon-statistics-facts/"
  - "https://mastodon-analytics.com/"
  - "https://gummysearch.com/r/selfhosted/"
  - "https://thehiveindex.com/communities/r-selfhosted/"
  - "https://gummysearch.com/r/privacy/"
  - "https://subredditstats.com/r/homelab"
  - "https://github.com/YOURLS/YOURLS"
  - "https://github.com/shlinkio/shlink"
  - "https://github.com/thedevs-network/kutt"
---

# Sizing: URL shortening

## Frame chosen

**Bottom-up addressable-user / usage sizing, not dollar TAM.**

shrnk is free, open-source, no-signup, and self-hostable, with no monetization model in the strategy.
A dollar TAM measures money that shrnk deliberately does not capture, so it cannot be the primary metric.
The question that matters for Gate 1 is: how many people could plausibly adopt shrnk as their shortener, given demonstrated privacy behavior or self-hosting behavior?
I therefore build a bottom-up funnel from sourced community/usage proxies down to an addressable-user count, per the two primary segments in the brief.
The dollar URL-shortener market is reported below as a secondary, indicative figure only.

This is a rough estimate with visible arithmetic: every figure below is either a sourced number (URL) or a clearly labeled `assumption`.
There is no third kind.

## Inputs

| # | Input | Value | Source / label | Confidence |
|---|---|---|---|---|
| 1 | Brave browser MAU (Sep/Oct 2025) | 101,000,000 | [brave.com](https://brave.com/blog/100m-mau/) | high |
| 2 | Firefox total active users (2025, estimates cluster ~140M; Mozilla cites 200M+ some periods) | 140,000,000 | [xtendedview](https://xtendedview.com/firefox-statistics/), [Mozilla data report](https://data.firefox.com/dashboard/user-activity) | medium |
| 3 | Mastodon MAU (2025, ~690K-785K across sources) | 750,000 | [expandedramblings](https://expandedramblings.com/index.php/mastodon-statistics-facts/), [mastodon-analytics](https://mastodon-analytics.com/) | medium |
| 4 | Global ad-blocker users (active; broad "at least sometimes" figure reaches 1.77B) | 900,000,000 | [backlinko](https://backlinko.com/ad-blockers-users) | medium |
| 5 | r/privacy members | 1,600,000 | [gummysearch](https://gummysearch.com/r/privacy/) | medium |
| 6 | r/selfhosted members | 797,000 | [gummysearch](https://gummysearch.com/r/selfhosted/), [thehiveindex](https://thehiveindex.com/communities/r-selfhosted/) | medium |
| 7 | r/homelab members | 1,000,000 | [subredditstats](https://subredditstats.com/r/homelab), [gummysearch](https://gummysearch.com/r/homelab/) | medium |
| 8 | YOURLS GitHub stars | 12,108 | [github.com/YOURLS/YOURLS](https://github.com/YOURLS/YOURLS) | high |
| 9 | Kutt GitHub stars | 10,958 | [github.com/thedevs-network/kutt](https://github.com/thedevs-network/kutt) | high |
| 10 | Shlink GitHub stars | 5,142 | [github.com/shlinkio/shlink](https://github.com/shlinkio/shlink) | high |
| A1 | Firefox users who are privacy-motivated (vs. habit/enterprise/legacy) | 40% | `assumption` | low |
| A2 | Cross-tool overlap among Brave + Firefox + Mastodon users | 10% dedup | `assumption` | low |
| A3 | Segment-1 users who share public links frequently (prosumer/creator) | 3% / 6% / 12% | `assumption` | low |
| A4 | Segment-1 users who would adopt a dedicated privacy shortener | 10% / 20% / 35% | `assumption` | low |
| A5 | Overlap: r/selfhosted members also in r/homelab | 55% | `assumption` | low |
| A6 | Reddit's coverage of the global self-hosting community | 40% | `assumption` | low |
| A7 | Self-hosters who want/deploy a URL shortener specifically | 5% / 12% / 25% | `assumption` | low |
| A8 | Cross-segment overlap (self-hosters are largely privacy-conscious) | 10% | `assumption` | low |

Note on ad-blocker users (input 4): they are the widest, weakest proxy (a person blocking ads is not necessarily someone who refuses tracking shorteners on principle).
I do not put them in the funnel; they sit in the Sensitivity note as an upside ceiling.

## Arithmetic

### Segment 1: privacy-conscious individuals & prosumers

**Step 1.1 - Build the privacy-committed anchor population (de-duplicated).**
Brave is the strongest mass-market privacy signal (blocks ads/trackers by default; users self-selected).
Firefox is a weaker signal, so it is discounted by A1.
Mastodon is small and mostly overlapping, included for completeness.

- Brave: 101,000,000
- Firefox privacy-motivated: 140,000,000 x 0.40 (A1) = 56,000,000
- Mastodon: 750,000
- Subtotal: 101,000,000 + 56,000,000 + 750,000 = 157,750,000
- Apply cross-tool dedup A2: 157,750,000 x 0.90 = 141,975,000

Anchor = **~142,000,000** privacy-committed individuals.

**Step 1.2 - Fraction who share public links frequently (A3), i.e. actually want a shortener.**

- Low: 142,000,000 x 0.03 = 4,260,000
- Base: 142,000,000 x 0.06 = 8,520,000
- High: 142,000,000 x 0.12 = 17,040,000

**Step 1.3 - Fraction of those who would adopt a dedicated privacy shortener (A4)** (most just paste the raw link or use a platform built-in).

- Low: 4,260,000 x 0.10 = 426,000
- Base: 8,520,000 x 0.20 = 1,704,000
- High: 17,040,000 x 0.35 = 5,964,000

**Segment 1 addressable users = 426,000 (low) / 1,704,000 (base) / 5,964,000 (high).**

### Segment 2: self-hosters & indie developers

**Step 2.1 - Build the unique self-hosting community anchor.**

- r/selfhosted: 797,000
- r/homelab: 1,000,000
- Dedup via A5 (55% of r/selfhosted also in r/homelab): unique add from r/selfhosted = 797,000 x (1 - 0.55) = 358,650
- Deduped Reddit self-hosting community = 1,000,000 + 358,650 = 1,358,650 (~1,359,000)
- Global scale-up via A6 (Reddit covers ~40% of the global community): 1,359,000 / 0.40 = 3,397,500 (~3,398,000)

Anchor per scenario:
- Low = r/selfhosted only = 797,000
- Base = deduped Reddit community = 1,359,000
- High = global self-hosters = 3,398,000

**Step 2.2 - Fraction who want/deploy a URL shortener specifically (A7)** (a shortener is one niche service among dozens a self-hoster might run).

- Low: 797,000 x 0.05 = 39,850 (~40,000)
- Base: 1,359,000 x 0.12 = 163,080 (~163,000)
- High: 3,398,000 x 0.25 = 849,500 (~850,000)

**Segment 2 addressable users = ~40,000 (low) / ~163,000 (base) / ~850,000 (high).**

**Step 2.3 - Floor check (demonstrated demand, not a funnel input).**
Stars on the three leading self-hosted shorteners:
YOURLS 12,108 + Kutt 10,958 + Shlink 5,142 = **28,208** stars.
Treating stars as a rough 1:1 floor for "developers who demonstrably want a self-hosted shortener," ~28,208 sits just below the low estimate (40,000).
This is a consistency check: the community that wants such a tool is larger than the pool that has starred the top three repos, as expected. Actual installs run some multiple above stars, so 28,208 is a conservative floor.

### Combined (both segments, de-duplicated)

- Sum low: 426,000 + 40,000 = 466,000
- Sum base: 1,704,000 + 163,000 = 1,867,000
- Sum high: 5,964,000 + 850,000 = 6,814,000

Apply cross-segment overlap A8 (many self-hosters already sit inside the Segment 1 privacy universe): x 0.90

- Low: 466,000 x 0.90 = 419,400 (~420,000)
- Base: 1,867,000 x 0.90 = 1,680,300 (~1,680,000)
- High: 6,814,000 x 0.90 = 6,132,600 (~6,130,000)

## Result

**Global addressable users (the metric that matters): ~0.42M (pessimistic) / ~1.68M (expected) / ~6.13M (optimistic).**

Broken out:
- Segment 1 (privacy-conscious individuals & prosumers): ~0.43M / ~1.70M / ~5.96M. Dominates the total (~91% of the base case).
- Segment 2 (self-hosters & indie developers): ~40K / ~163K / ~850K, with a demonstrated-demand floor of ~28K (GitHub stars).

### Secondary: dollar market (indicative only, shrnk captures $0 of it by design)

Commercial estimates for the paid URL-shortener market diverge widely and sit behind paywalled methodologies; treat as indicative, low confidence:
- "URL shortening services" ~USD 2.0B in 2024, projected ~USD 4.53B by 2032 ([Verified Market Research](https://www.verifiedmarketresearch.com/product/url-shortening-services-market/)).
- "URL shortener" market ~USD 503.67M in 2025, projected ~USD 2.51B by 2034 ([The Insight Partners](https://www.theinsightpartners.com/reports/url-shortener-market)).
- Narrow "URL shortener software" ~USD 150M in 2024 ([Markets and Trends](https://www.marketsizeandtrends.com/report/url-shortener-software-market/)).

This is monetized-SaaS revenue (Bitly, Rebrandly, Short.io). It matters here only as a signal that demand for shortening is large and paid tooling exists; it is not shrnk's addressable target.

## Sensitivity

**The single assumption that moves the result most is A3, the Segment-1 "shares public links frequently / prosumer" fraction (3% / 6% / 12%).**
It has the widest multiplier spread (4x) and sits on the largest anchor (~142M), so it compounds hardest.
Flexing A3 alone from base 6% to high 12% (holding all else at base) raises the combined base from ~1.68M to ~3.21M, roughly a 1.9x swing.
A4 (adoption rate, 3.5x spread) is a close second: flexing it alone to 35% raises the combined base to ~2.83M.

Lower-impact levers, for reference:
- The Brave-plus-Firefox anchor is well sourced; dropping to Brave-only (101M) moves the combined base down only ~26% (to ~1.24M), less than either behavioral rate.
- Segment 2 assumptions (A5, A6, A7) barely move the total because Segment 2 is <10% of the base case.
- Ad-blocker users (~900M active, up to 1.77B broad) are the theoretical ceiling: if the privacy universe were anchored there instead of on privacy browsers, the top of the funnel grows ~6x. I treat this as an unmodeled upside, not a scenario, because ad-blocking is a much weaker signal of "refuses tracking shorteners on principle."

### Confidence and caveats

- Sourced population figures (browsers, subreddits, GitHub stars) are medium-to-high confidence.
- Every behavioral conversion rate (A1-A8) is a low-confidence labeled assumption; these, multiplied together, are where the range comes from and where a reviewer should push hardest.
- Reddit stopped publishing official subscriber counts (May 2026 API changes), so inputs 5-7 come from third-party aggregators and are time-stamped snapshots, not official totals.
- Search budget: 10 web searches used (at the ~10 cap). Exact GitHub star counts and subreddit sizes were pinned via direct fetches (Reddit's own about.json was blocked). No shortfall to report, but r/privacy and r/selfhosted counts rely on a single aggregator each.
