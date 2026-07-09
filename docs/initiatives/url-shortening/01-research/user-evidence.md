---
initiative: "url-shortening"
stage: 1-research
status: final
authors: ["@jmanuelrosa", "1-user-evidence"]
date: "2026-07-09"
sources:
  - "https://news.ycombinator.com/item?id=21777722"
  - "https://news.ycombinator.com/item?id=40843683"
  - "https://news.ycombinator.com/item?id=45287923"
  - "https://github.com/shlinkio/shlink"
  - "https://blog.mail-list.com/long-url-solution/"
  - "https://lock.pub/en/blog/anonymous-url-shortener"
---

# User evidence: URL shortening

Public-signal research testing the brief's three untested assumptions against what real users say in the open.
Scope of this seat: user voices only (forums, Show HN, issue trackers, reviews). Market sizing and competitor feature depth are other seats.

## Method and its limits (read before trusting the verdicts)

- Budget: 9 web searches used (cap ~10). The 9th errored, so no budget remains.
- Hacker News comment text was pulled through the HN Algolia API (`hn.algolia.com/api/v1/items/{id}`) and a summarizing fetch. Where I re-fetched the same thread twice, the 2019 thread returned identical wording including original typos (`ubfuscate`, `wantend`), so I treat those as verbatim and keep usernames. The 2024 thread returned **inconsistent usernames across two fetches** for the same quotes, so for that thread I keep the quote wording but attribute to "a commenter" and rely on the thread URL for verification.
- **Reddit is fully inaccessible to this tool** (both `www.reddit.com` and `old.reddit.com` fetches were blocked, and `allowed_domains: reddit.com` returned HTTP 400 "not accessible to our user agent"). The brief's two primary segments are literally defined as the r/selfhosted and r/privacy crowds, and I could not sample or quote either directly. The search engine returned only its own prose summaries of Reddit, which are not citable quotes and are excluded from the Evidence section. **This is the single biggest gap in this report** and should become an Open Question for the PRD (see Signal strength).
- Mastodon (named in the brief and smoke-test plan) was not sampled; no budget remained. Gap.

---

## Evidence (verbatim user quotes only)

Quotes below are reproduced as extracted, each with source URL, date, and the venue/segment it came from. Vendor/marketing sources are quarantined in their own subsection because they are not user voices.

### Assumption 1: Sharing long URLs is a real, frequent pain

Source thread: Show HN "An open-source alternative to Bitly", 2024-07-01, https://news.ycombinator.com/item?id=40843683 (venue: Hacker News; segment: indie devs / prosumers, adjacent to the brief's segment 1).

- A commenter, on SMS: "We shorten them so SMS is less annoying to read."
- moribvndvs (username consistent across both fetches): unshortened URLs "got flagged as spam by automated systems and end users more than shortened."
- A commenter, on input friction: long links are a problem when "people have to type them into devices with no physical keyboard."

No organic standalone "long URLs are driving me crazy" complaint was found. Every long-URL pain statement above appears as incidental justification inside a shortener-launch thread, i.e. from people already sold on shortening.

### Assumption 2: Privacy-conscious users actively refuse mainstream shorteners on principle

Source thread: Show HN "I built a FOSS service to protect against link shorteners tracking us", 2019-12-12, https://news.ycombinator.com/item?id=21777722 (venue: Hacker News; segment: privacy-conscious individuals, matches brief segment 1). Wording verified verbatim (original typos preserved).

- l1am0 (project author): "I came to work on this as I wantend to not get bothered with the short link services (and the links behind them) tracking me."
- l1am0: "Link shorteners are also used to ubfuscate tracking urls. E.g you can hide https://fb.com/?utm_source=hackernews&other_tracking_parameter=trackallot behind a nice looking bit.ly/fb url."
- notduncansmith: "I believe you gain privacy by running it yourself, since you're no longer submitting a portion of your browsing history to a third party."
- iudqnolq: "Reminds me when security researchers used data Bit.ly exposes to go from one url shortened by Russian military intelligence to the hundreds of other short URLs they made for phishing emails."

Behavioral signal (not a quote, but concrete): the thread exists because someone built and shipped a FOSS service plus a browser extension whose only purpose is to defeat shortener tracking. Building the tool is a stronger signal than any single complaint.

### Assumption 3: Self-hosters want a shortener they can run and audit themselves

Source thread: same 2019 Show HN, https://news.ycombinator.com/item?id=21777722.

- l1am0 (project author), on auditing by running it: "that's why the project is open source and if you want to be really sure what happens here, run it yourself. The browser extension can be easily (in the settings) tweaked to use your own server instead of unshort.link."
- notduncansmith: "The README for the server claims 'You can build & run it yourself for even better privacy'."

Source thread: Show HN "An open-source alternative to Bitly", 2024-07-01, https://news.ycombinator.com/item?id=40843683 (2024-thread usernames unreliable; quotes attributed to "a commenter").

- A commenter, on control and link rot: "having control of your data is safer. Even if the supplier disappears, it is possible to quickly switch to another platform."
- Brajeshwar: "Tip: If one wants to run an indie or personal or family/friends shortlink for easy sharing, try to have it on your own domain."

Adoption signal (concrete, not a quote): the self-hosted shortener Shlink shows **5.1k GitHub stars / 402 forks**, tagline "The definitive self-hosted URL shortener," https://github.com/shlinkio/shlink. Multiple other maintained self-hosted shorteners surfaced repeatedly in results (YOURLS, Kutt, Polr, Dub), indicating an established supply that a self-hosting audience keeps alive.

### Secondary / vendor sources (NOT user voices, do not cite as demand)

Included only to show the problem framing exists in the market; both have a commercial interest in the thesis.

- mail-list.com (email vendor blog), https://blog.mail-list.com/long-url-solution/: frames long URLs as "just that.....long. And annoying," and notes email clients insert line breaks that split a link across lines and make it non-clickable.
- lock.pub (a privacy shortener's own blog), https://lock.pub/en/blog/anonymous-url-shortener: articulates the brief's exact thesis, "You cannot opt your recipients out," and the contradiction of using a VPN/encrypted email "only to share a Bit.ly link that logs every click." This is marketing copy, not an observed user.

---

## Inference (my reading of the evidence, kept separate from it)

Each inference is marked with what would confirm or refute it.

- **The long-URL pain is real but low-intensity and taken for granted, not a burning unmet need.** The concrete pains (SMS readability, typing on devices, spam-filter flagging) are named by users, but always as asides by people already using a shortener. I read this as "shortening is a solved-enough utility," which is a weak pull for a *new* product on this axis alone.
  - Confirm: organic complaint threads in the target segments (r/selfhosted, r/privacy, Mastodon) where users describe long-URL sharing as an active frustration with no acceptable option. Refute (of my inference): finding such threads would upgrade Assumption 1 to clearly supported.

- **Privacy aversion to shorteners is genuine and principle-driven, but the loudest evidence is about not wanting to BE tracked as a clicker/recipient, more than link creators refusing bit.ly when they themselves need to shorten.** People build extensions to unshort and de-track links; that proves the principle. The brief's specific framing (creator refuses bit.ly on principle) is adjacent and plausible but only partially quoted.
  - Confirm: quotes from link creators saying they will not route their own shared links through bit.ly/tinyurl. Refute: creators saying they happily use bit.ly and only dislike clicking others' short links.

- **Self-hosters clearly want, and already run, self-hosted shorteners, which cuts both ways for shrnk.** The 5.1k-star Shlink plus a cluster of maintained alternatives is strong demand evidence for Assumption 3, but the same fact means this segment is already served. That directly loads Gate 0 kill-criterion #3 (differentiated gap), which is the competitive seat's call, not mine. shrnk's edge would have to be "provably non-tracking + no-signup + easier to run," not "self-hostable" alone.
  - Confirm/refute belongs to the competitive-research seat: does any incumbent already combine self-hostable + provably-non-tracking + zero-signup?

- **The evidence base skews to Hacker News (indie devs / builders), not the privacy-individual and homelab Reddit segments the brief actually names.** HN over-indexes on people who solve this by building. The two primary segments live on Reddit/Mastodon, which I could not reach. Any confidence here is confidence about HN, extrapolated.
  - Confirm: a Reddit/Mastodon pass (manual or via a tool that can reach them) showing the same sentiments in the named communities.

---

## Signal strength (honest verdict)

**Overall: moderate on the privacy and self-host axes, quiet-to-moderate on the long-URL-pain axis, and structurally incomplete because the two named segments' home platform (Reddit) could not be sampled.**

The signal is real but not loud. Nobody is screaming for this. What exists is a steady undercurrent: privacy-minded people distrust shortener tracking enough to build countermeasures, and self-hosters demonstrably run their own shorteners at scale (Shlink's 5.1k stars). The long-URL pain is acknowledged as a chore, not railed against as a crisis. Crucially, the strongest demand signal (a thriving self-hosted-shortener ecosystem) doubles as the strongest threat to differentiation.

### Per-assumption verdicts

| # | Assumption | Verdict | Confidence | Strongest citation |
|---|---|---|---|---|
| 1 | Long URLs are a real, frequent pain | **Mixed** (pain named, low intensity, no organic complaint found) | Low-medium | HN 40843683: SMS, device-typing, spam-flagging asides |
| 2 | Privacy users refuse mainstream shorteners on principle | **Supported**, with a caveat (evidence leans "don't track ME as a clicker" more than "I refuse to create bit.ly links") | Medium | HN 21777722: l1am0 built a FOSS anti-tracking unshortener "to not get bothered with the short link services ... tracking me" |
| 3 | Self-hosters want a shortener they run and audit | **Supported** | Medium-high | Shlink 5.1k stars, "The definitive self-hosted URL shortener"; HN 21777722 "run it yourself" to audit |

### Open questions handed to the PRD

1. Reddit (r/selfhosted, r/privacy) and Mastodon, the brief's own segments, were not sampled because the tooling cannot reach Reddit. Rerun this pass with a Reddit-capable method before treating segment sentiment as settled.
2. Is there direct evidence of link *creators* (not just clickers) refusing bit.ly on principle? Assumption 2 is supported mainly from the clicker/recipient angle.
3. Assumption-1 intensity is unresolved: is long-URL sharing a pain people would switch tools for, or a solved chore? The smoke test's reply sentiment is the cheapest way to settle it.
4. The self-hoster demand that supports Assumption 3 is already met by Shlink/YOURLS/Kutt. Confirm with the competitive seat whether the "provably non-tracking + no-signup" combination is a real, empty gap (Gate 0 kill-criterion #3).
