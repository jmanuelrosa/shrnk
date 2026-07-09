---
initiative: "url-shortening"
stage: 1-research
status: final
authors: ["@jmanuelrosa", "1-competitive-research"]
date: "2026-07-09"
sources:
  - "https://bitly.com/pages/privacy"
  - "https://bitly.com/blog/bitly-free-plan/"
  - "https://www.301.pro/blog/what-bitly-free-plan-actually-gives-you.html"
  - "https://news.ycombinator.com/item?id=43049525"
  - "https://tinyurl.com/app/privacy-policy"
  - "https://lunyb.com/blog/tinyurl-review-2026-still-worth-using-mopn4ekb"
  - "https://github.com/YOURLS/YOURLS"
  - "https://yourls.org/"
  - "https://github.com/shlinkio/shlink"
  - "https://shlink.io/"
  - "https://github.com/thedevs-network/kutt"
  - "https://noted.lol/kutt/"
  - "https://github.com/dubinc/dub"
  - "https://techcrunch.com/2025/01/16/dub-co-is-an-open-source-url-shortener-and-link-attribution-engine-packed-into-one/"
  - "https://github.com/Snazzah/stub"
  - "https://github.com/SinTan1729/chhoto-url"
  - "https://github.com/miantiao-me/Sink"
  - "https://sink.cool/"
  - "https://github.com/sjdonado/bit"
  - "https://urlvanish.com/"
  - "https://sniplinks.in/"
  - "https://linkshrink.dev/"
  - "https://fyn.link/"
  - "https://lock.pub/en/blog/anonymous-url-shortener"
  - "https://blog.choto.co/best-url-shorteners-for-privacy/"
  - "https://linklyhq.com/blog/best-url-shorteners"
  - "https://medevel.com/38-self-hosted-url-shortner/"
---

# Competitive research: URL shortening

## Scope and method

This maps who solves the brief's problem today for its two named segments: (1) privacy-conscious individuals/prosumers who won't route links through bit.ly and don't want to track clickers, and (2) self-hosters/indie devs who want a shortener they run and audit. It answers Kill criterion #3 explicitly: *is there already a maintained, popular, self-hostable, provably-non-tracking shortener serving this segment?*

**Budget used:** 10 web searches (the hard cap) plus 5 direct GitHub page fetches (fetches do not count against the search cap). I hit the search cap and stopped; see [Coverage gaps](#coverage-gaps-what-i-could-not-verify) for what remains unverified.

**Evidence vs. inference:** every factual claim carries a source URL and is treated as *evidence (observed, cited)*. My own reasoning is labeled `[inference]` inline. Where a number or fact is not sourced, it is marked `unknown`.

---

## Segment 1 competitors: mainstream hosted shorteners

### Bitly (bit.ly)

- **What it is:** the market-leading hosted link-management/analytics platform.
- **How it solves the problem:** paste a URL, get a short bit.ly link; branded domains, QR codes, analytics on paid tiers.
- **Privacy posture (the core issue for this segment):**
  - Bitly automatically collects data about every interaction (clicks/views) with every link, including IP address and IP-derived location, referrer, timestamp, device/browser/OS, and cookies and mobile advertising identifiers ([bitly.com/pages/privacy](https://bitly.com/pages/privacy)). Its policy states it does not tie this to the individual clicker's identity, but the per-click collection itself is what this segment objects to ([bitly.com/pages/privacy](https://bitly.com/pages/privacy)).
  - Bitly may share collected information with third-party business partners for marketing/analytics purposes ([bitly.com/pages/privacy](https://bitly.com/pages/privacy)).
  - As of 2025 Bitly introduced an **interstitial preview/ad page on all free-plan links**; the clicker sees an ad-bearing preview before the redirect (removable only by upgrading to a paid plan) ([bitly.com/pages/privacy](https://bitly.com/pages/privacy); community discussion: [news.ycombinator.com/item?id=43049525](https://news.ycombinator.com/item?id=43049525)).
- **Signup / pricing:** anonymous users can create links, but viewing any analytics requires an account ([bitly.com/pages/privacy](https://bitly.com/pages/privacy)). The free plan is now capped at ~5 short links/month and excludes click/scan analytics for short links; real link analytics start at the Core plan ~$10/month ([bitly.com/blog/bitly-free-plan/](https://bitly.com/blog/bitly-free-plan/); [301.pro summary](https://www.301.pro/blog/what-bitly-free-plan-actually-gives-you.html)).
- **Gap vs. brief:** the antithesis of the brief. Tracks clickers by default, injects ads on free links, shares data with partners, and gates basics behind a login/paywall. This is exactly the tool the brief's segment 1 refuses to use. `[inference]` Bitly's 2025 shift to ads-on-free-links and a 5-link cap makes it *more* vulnerable to a privacy-first alternative than it was historically.

### TinyURL

- **What it is:** long-running (since ~2002) hosted shortener known for no-signup basic shortening.
- **How it solves the problem:** paste, shorten, done; no account needed for the basic case. Accounts/paid tiers add branded domains, analytics, custom aliases ([lunyb.com TinyURL review 2026](https://lunyb.com/blog/tinyurl-review-2026-still-worth-using-mopn4ekb)).
- **Privacy posture:**
  - Uses cookies and tracking technologies (beacons, tags, scripts); on mobile collects device ID, IP, OS, browser, and other diagnostics ([tinyurl.com/app/privacy-policy](https://tinyurl.com/app/privacy-policy)).
  - A 2026 review reports it logs IP addresses, click timestamps, referrer data, and user agents, and reserves the right to share aggregated data with partners ([lunyb.com review](https://lunyb.com/blog/tinyurl-review-2026-still-worth-using-mopn4ekb)).
  - Does **not** honor browser "Do Not Track" signals ([tinyurl.com/app/privacy-policy](https://tinyurl.com/app/privacy-policy)).
- **Signup / pricing:** no signup for basic shortening; account only for paid features ([lunyb.com review](https://lunyb.com/blog/tinyurl-review-2026-still-worth-using-mopn4ekb)).
- **Gap vs. brief:** frictionless (no signup) but still tracks clickers (IP, referrer, user agent) and ignores DNT, so it fails the "don't expose the people who click" requirement. `[inference]` TinyURL is the closest incumbent to shrnk's *frictionless* promise, but not its *privacy* promise; it is the "good enough, no-signup" default shrnk must beat on privacy specifically.

---

## Segment 2 competitors: self-hostable open-source shorteners

Star counts and dates below were read directly from the GitHub repos on 2026-07-09 (high confidence). The critical nuance for this brief is **default click-tracking behavior**: nearly all popular self-hosted shorteners advertise per-click analytics (stats, referrers, geo) as a headline feature, i.e. they *do* track clickers by default. Self-hosting gives you *data ownership*, which is not the same as *not tracking the clicker*.

### YOURLS ("Your Own URL Shortener")

- **What it is:** the de-facto standard self-hosted shortener; PHP/MySQL ([github.com/YOURLS/YOURLS](https://github.com/YOURLS/YOURLS); [yourls.org](https://yourls.org/)).
- **Popularity / maintenance:** **12.1k GitHub stars**, MIT license, latest release v1.10.4 on 2026-05-23, active CI and ongoing issues/PRs -> actively maintained ([github.com/YOURLS/YOURLS](https://github.com/YOURLS/YOURLS)).
- **Tracking posture:** built-in stats are a *headline feature*: historical click reports, referrer tracking, and visitor geo-location by default ([yourls.org](https://yourls.org/)). A plugin ecosystem (200+ plugins) includes privacy-adjacent ones (e.g., ignore bot hits) ([medevel.com list](https://medevel.com/38-self-hosted-url-shortner/)).
- **Gap vs. brief:** popular + maintained + self-hostable + MIT, but it **tracks clickers (referrers + geo) by default**. Its privacy story is data ownership, not non-tracking. `[inference]` Not "provably non-tracking" out of the box; you'd have to configure/plug your way there, and its dated PHP admin UX is a wedge for a more polished, no-signup-first product.

### Shlink

- **What it is:** modern, API-first self-hosted shortener; PHP, multi-DB ([shlink.io](https://shlink.io/); [github.com/shlinkio/shlink](https://github.com/shlinkio/shlink)).
- **Popularity / maintenance:** **5.1k GitHub stars**, MIT license, latest release v5.1.5 on 2026-06-22, 157 releases, ~4,800 commits -> actively maintained by Alejandro Celaya since 2016 ([github.com/shlinkio/shlink](https://github.com/shlinkio/shlink)).
- **Tracking posture:** collects visit stats on every click by default: geolocation, device, browser, OS, referrer, timestamp; offers **optional IP anonymization for GDPR** ([shlink.io](https://shlink.io/)). Geolocation needs a free MaxMind GeoLite2 key ([github.com/shlinkio/shlink](https://github.com/shlinkio/shlink)).
- **Gap vs. brief:** maintained + self-hostable + MIT, but visit analytics (incl. geo) are a core, on-by-default feature. IP anonymization exists but is opt-in, not the design default. `[inference]` Closer to GDPR-compliant tracking than to non-tracking; still fails the brief's "doesn't track clickers" bar in its default posture.

### Kutt (kutt.to)

- **What it is:** modern Node.js shortener, self-hostable or usable on a hosted instance; the closest incumbent to a privacy angle ([github.com/thedevs-network/kutt](https://github.com/thedevs-network/kutt); [noted.lol/kutt](https://noted.lol/kutt/)).
- **Popularity / maintenance:** **11k GitHub stars**, MIT license, latest release v3.2.6 on 2026-07-05 -> actively maintained ([github.com/thedevs-network/kutt](https://github.com/thedevs-network/kutt)).
- **Tracking posture:** marketing/community sources say Kutt **does not track your IP or sensitive data** and offers per-link private stats (clicks, referrers, locations, devices) rather than third-party tracking ([noted.lol/kutt](https://noted.lol/kutt/)). The repo's `SERVER_IP_ADDRESS` var is display-only ([github.com/thedevs-network/kutt](https://github.com/thedevs-network/kutt)). Analytics are described as "pretty basic" ([noted.lol/kutt](https://noted.lol/kutt/)).
- **Signup/friction:** supports anonymous link creation (can be disabled for private instances) ([noted.lol/kutt](https://noted.lol/kutt/)). Note: the original **kutt.it** domain was lost and may now be a phishing site; the project directs users to **kutt.to** ([noted.lol/kutt](https://noted.lol/kutt/)) `[inference: this domain-loss is a trust wound shrnk could exploit with a stable brand]`.
- **Gap vs. brief:** this is the **strongest existing competitor to shrnk's positioning** for both segments: popular, maintained, self-hostable, MIT, anonymous creation, and a stated no-IP-tracking stance. Its weaknesses: it still records referrers/locations/devices per link, its no-tracking claim is a *marketing statement rather than a provable/audited design guarantee*, and its analytics-and-management framing centers the link *owner*, not the *clicker*'s privacy. `[inference]` shrnk's differentiation against Kutt is not "we're private and they're not" but "provably/by-design non-tracking, no-signup-first, and one trusted brand spanning hosted + self-host."

### Dub (dub.co)

- **What it is:** modern open-core "link attribution platform"; Next.js; used by Framer, Perplexity, Twilio, Buffer etc. ([github.com/dubinc/dub](https://github.com/dubinc/dub); [techcrunch.com 2025-01-16](https://techcrunch.com/2025/01/16/dub-co-is-an-open-source-url-shortener-and-link-attribution-engine-packed-into-one/)).
- **Popularity / maintenance:** **23.9k GitHub stars** (the most-starred here), AGPLv3 **open-core** (enterprise `/ee` features under commercial license), ~25k commits, actively maintained ([github.com/dubinc/dub](https://github.com/dubinc/dub)).
- **Tracking posture:** analytics/attribution is the *entire point* of the product: click analytics, device/geo targeting, conversion tracking, revenue/affiliate attribution, Stripe/Shopify integration; uses Tinybird for analytics ([github.com/dubinc/dub](https://github.com/dubinc/dub); [techcrunch.com](https://techcrunch.com/2025/01/16/dub-co-is-an-open-source-url-shortener-and-link-attribution-engine-packed-into-one/)).
- **Self-hosting friction:** historically hard to self-host (built on Vercel/serverless/Upstash with hardcoded domains); a community fork, **Snazzah/stub**, exists specifically to make it self-hostable on a normal server ([github.com/Snazzah/stub](https://github.com/Snazzah/stub)).
- **Gap vs. brief:** popular + maintained + technically self-hostable, but it is the **conceptual opposite** of the brief: it exists to track and attribute conversions, is open-core (not fully free), and targets marketing teams, not privacy-first individuals or homelabbers. Fails "provably non-tracking" by design.

### Lightweight / privacy-leaning self-hosted projects (the real Kill-criterion-#3 candidates)

These smaller projects are the ones that *do* aim at "self-hosted and doesn't track the clicker." They match the design intent but appear far less adopted than YOURLS/Kutt/Shlink/Dub.

- **Chhoto URL** (`SinTan1729/chhoto-url`): Rust, tiny (~6 MB image, <5 MB RAM), explicit **no-tracking philosophy** - tracks only the *number* of link hits, no personal data, no user tracking, and rejects cookies/consent-popups on principle; actively developed (v7 released) ([github.com/SinTan1729/chhoto-url](https://github.com/SinTan1729/chhoto-url); [blog.choto.co](https://blog.choto.co/best-url-shorteners-for-privacy/)). **Star count: unknown** (not fetched; search cap hit). This is the closest existing match to shrnk's exact design intent.
- **Sink** (`miantiao-me/Sink`): runs 100% on Cloudflare (Pages/KV/Analytics Engine); "no user tracking beyond your analytics," near-zero cost; self-hosted only in the sense that you deploy/control it on Cloudflare ([github.com/miantiao-me/Sink](https://github.com/miantiao-me/Sink); [sink.cool](https://sink.cool/)). Still ships an analytics dashboard by default. Star count: unknown.
- **bit** (`sjdonado/bit`): "fast, lightweight, self-hosted URL shortener with minimal click tracking" ([github.com/sjdonado/bit](https://github.com/sjdonado/bit)). Popularity/maintenance: unknown.
- **Polr / shrtn.io** and similar: cited as "no default tracking" / "no external analytics" options ([blog.choto.co](https://blog.choto.co/best-url-shorteners-for-privacy/)). Maintenance status: unknown (Polr in particular is often described as low-activity; not verified here). `[inference]` treat as long-tail, not credible threats without verification.
- **Discovery note:** curated lists show a *very* crowded field (e.g., "38 self-hosted URL shorteners") ([medevel.com](https://medevel.com/38-self-hosted-url-shortner/); [linklyhq.com 30+ tools](https://linklyhq.com/blog/best-url-shorteners)). `[inference]` The self-hosted shortener space is commoditized at the code level; scarcity is in *trust, polish, adoption, and a credible privacy brand*, not in the existence of a shortener binary.

---

## Segment 1 competitors: privacy-branded hosted shorteners

A cluster of small hosted services explicitly market "no signup, no ads, no tracking." They target the same prosumer as shrnk's hosted side, but all share the same weaknesses: small/unknown adoption, and no-tracking claims that are **not independently verifiable** because they are closed hosted services (self-marketing only).

- **URLVanish** ([urlvanish.com](https://urlvanish.com/)): anonymous, no signup/login/ads; claims minimal data, no browsing tracking, no third-party sharing, direct redirects; free QR + API.
- **Sniplinks** ([sniplinks.in](https://sniplinks.in/)): no signup/ads/tracking; claims no IP logging, no cookies, no fingerprinting; also offers a "database-free" self-contained link mode. Free forever, no paid tier.
- **LinkShrink** ([linkshrink.dev](https://linkshrink.dev/)): no account/ads/tracking; developer-friendly no-auth API; "tracks clicks without tracking users" (counter only).
- **FynLink** ([fyn.link](https://fyn.link/)): privacy-first, zero ads/trackers, no account/API key; **client-side encryption** of link data; free tier limited to a 30-day max expiry (default 2 days).
- **LOCK.PUB** ([lock.pub/en/blog/anonymous-url-shortener](https://lock.pub/en/blog/anonymous-url-shortener)): no click tracking by default (no analytics cookies, no IP logging, no fingerprinting), but every link is password-gated - a feature for some, friction for most.
- **l8.nu / DJOBOX.BE**: minimalist no-login/no-ads/no-tracker redirectors ([blog.choto.co](https://blog.choto.co/best-url-shorteners-for-privacy/)).

**Gap vs. brief:** these prove there is *market demand and marketing whitespace* for "private, no-signup shortener," but each is (a) not self-hostable/auditable, (b) small and unproven, and (c) making unverifiable trust claims. `[inference]` None combines a credible/known brand with a *provable* (open-source, self-hostable) guarantee, which is exactly shrnk's proposed wedge; several also add friction (mandatory passwords, short expiry) that shrnk avoids.

---

## The do-nothing / DIY alternative (required)

- **Do nothing - post the full long URL.** For the privacy-conscious prosumer, the honest default is often to just paste the raw link (or let the platform auto-unfurl it) rather than route through any tracker. `[inference]` This is the real baseline competitor for segment 1: the pain of an ugly/broken link is frequently tolerated precisely *because* every shortener has felt like a privacy tax. shrnk's job is to make "short" no longer require accepting tracking.
- **Roll-your-own / minimal scripts.** Self-hosters can already stand up YOURLS/Shlink/Kutt/Chhoto in minutes, or write a tiny redirect map (e.g., a static redirect list, a Cloudflare Worker, or a few lines of app code). `[inference]` For segment 2 the DIY bar is genuinely low, so shrnk cannot win on "a shortener exists" - it must win on being the *obviously trustworthy, well-documented, provably-non-tracking, low-maintenance* default the community recommends by name.

---

## Gaps nobody covers (openings shrnk could own)

1. **One trusted brand spanning both segments.** No single product credibly serves *both* the no-signup hosted prosumer *and* the self-hosting homelabber under one privacy-first identity. Kutt is closest but is management/analytics-framed and lost its primary domain ([noted.lol/kutt](https://noted.lol/kutt/)); the privacy-branded hosted services aren't self-hostable ([urlvanish.com](https://urlvanish.com/), [sniplinks.in](https://sniplinks.in/)). `[inference]`
2. **Provable, not just claimed, non-tracking.** The hosted "no tracking" services can't be audited; the popular self-hosted ones track by default. A shortener whose non-tracking is *demonstrable* (open source + self-hostable + non-tracking as the enforced default, ideally with clicker-facing proof) is an unoccupied trust position. `[inference]`
3. **Clicker-privacy as the headline, not owner-analytics.** Every incumbent frames value around what the link *owner* learns (stats, geo, referrers). No mainstream player leads with protecting the *person who clicks*. That framing is open. `[inference]`
4. **Polish + adoption where the private niche is currently fragmented.** The genuinely non-tracking self-hosted projects (Chhoto, bit, shrtn.io) are tiny and low-visibility; the polished/popular ones (Kutt, Dub, Shlink) track by default. A product that is *both* polished/popular *and* non-tracking-by-default would consolidate a fragmented niche. `[inference]`

---

## Kill criterion #3 verdict (explicit)

> Kill if Stage 1 finds "a maintained, popular, self-hostable, provably-non-tracking shortener already serving the segment (i.e. no differentiated gap to win)."

**Verdict: NOT triggered - a differentiated gap remains, but it is narrower than the brief assumes.** No single existing tool satisfies all four conditions {maintained AND popular AND self-hostable AND provably-non-tracking-by-default} at once:

- The **popular + maintained + self-hostable** leaders all **track clickers by default** as a headline feature: YOURLS (12.1k stars, referrer+geo by default), Shlink (5.1k, geo/device/referrer by default, opt-in IP anonymization), Dub (23.9k, attribution *is* the product) ([github.com/YOURLS/YOURLS](https://github.com/YOURLS/YOURLS); [github.com/shlinkio/shlink](https://github.com/shlinkio/shlink); [github.com/dubinc/dub](https://github.com/dubinc/dub)).
- **Kutt** (11k stars, MIT, actively maintained, anonymous creation, stated no-IP-tracking) is the **nearest miss** and the single most important competitor to position against; but it still records per-link referrers/locations/devices, its no-tracking is a marketing claim rather than an enforced/provable default, and it lost its primary domain ([github.com/thedevs-network/kutt](https://github.com/thedevs-network/kutt); [noted.lol/kutt](https://noted.lol/kutt/)).
- The **purpose-built non-tracking self-hosted** projects (**Chhoto URL** especially, plus bit, Sink, shrtn.io) match the *design intent* but are **not "popular"** relative to the incumbents (adoption low/unknown) ([github.com/SinTan1729/chhoto-url](https://github.com/SinTan1729/chhoto-url); [github.com/miantiao-me/Sink](https://github.com/miantiao-me/Sink); [github.com/sjdonado/bit](https://github.com/sjdonado/bit)).
- The **privacy-branded hosted** services (Sniplinks, URLVanish, FynLink, LOCK.PUB, etc.) are **not self-hostable/auditable** and are small/unproven ([sniplinks.in](https://sniplinks.in/); [urlvanish.com](https://urlvanish.com/); [fyn.link](https://fyn.link/); [lock.pub](https://lock.pub/en/blog/anonymous-url-shortener)).

**So the gap shrnk can win is not "no non-tracking self-hosted shortener exists" (Chhoto already does that technically). The winnable gap is: a trusted, polished, provably-non-tracking shortener that is *both* frictionless-hosted-no-signup for prosumers *and* self-hostable/auditable for the homelab crowd, under one credible privacy brand - a combination no current player occupies.** `[inference, but grounded in the cited evidence above]`

**Caveat for the PRD writer:** because Chhoto URL and the privacy-branded hosted cluster already exist, shrnk's differentiation must be defended on *trust, adoption, polish, dual-segment reach, and provability*, not on being first to the feature. If a smoke test surfaces that the community already recommends Chhoto/Kutt by name as "good enough and private," criterion #2 (sentiment) becomes the more real threat than #3.

---

## Coverage gaps (what I could not verify)

Hit the 10-search hard cap; the following remain open:

- **Exact popularity/maintenance of the non-tracking niche projects**: star counts and last-commit dates for **Chhoto URL, Sink, bit, shrtn.io, Polr** were not fetched. This matters because Chhoto is the closest match to shrnk's intent; its true adoption directly sharpens the Kill-#3 verdict. `[open point]`
- **Independent verification of hosted privacy services' no-tracking claims**: URLVanish/Sniplinks/LinkShrink/FynLink/LOCK.PUB claims come from their own marketing only; none independently audited here. `[open point]`
- **YOURLS/Shlink "by default" tracking**: confirmed as advertised headline features, but I did not read source code to confirm whether a totally-tracking-free config is a first-class supported mode vs. a hack. `[open point]`
- **Sizing signals** (e.g., r/selfhosted or Mastodon community sizes) are out of scope for this competitive file and belong to the sizing seat.
