---
initiative: "url-shortening"
stage: 3-red-team
status: final
authors: ["@jmanuelrosa", "3-red-team"]
date: "2026-07-09"
sources: ["02-prd.md"]
---

# Red-team report: URL shortening

## My independent reading (before critique)

Reading only the PRD: this builds the foundational flow of a product called **shrnk**, a URL shortener.
A user (or an unauthenticated API caller) submits a long URL and gets back a short link, with no account, email, or login anywhere in the default path.
Following the short link redirects to the original URL while storing nothing that identifies the person clicking (no IP, cookie, fingerprint, or per-click referrer), only aggregate counts.
The whole service is open source and self-hostable with no dependency on a shrnk-run backend.
It targets two groups: privacy-conscious individuals/prosumers who post links publicly, and self-hosters/indie developers who want a shortener they can run and audit.
The stated "why": every convenient shortener today forces tracking, ads, or link rot on creators and clickers, and shrnk is the trusted, provably non-tracking alternative that both segments share under one brand.

I could form this reading, so finding #1 is not "two engineers would read the whole thing differently." But several individual requirements and every metric row do fail that test, and the document contradicts itself in load-bearing places. Those are below.

---

## Challenge 1 - The "anonymous activation rate" metric cannot mean what it says

**Severity: blocker**
**Location:** Goals & success metrics, row "Anonymous activation rate (O1/KR1.2)"; Non-goal 5; R3.

The metric is defined as "% of links created without an account" with a target of 30%.
But Non-goal 5 states "the foundational flow is anonymous only," and R3 states "Creating a link never requires an account, email, or login at any point in the default flow."
If the only shipping flow is anonymous, then 100% of links are created without an account by construction, and a "30%" target is not a target anyone can move, miss, or interpret. There is no account-based creation path in scope for the other 70% to come from.
The metric silently assumes a feature (optional accounts) that Non-goal 5 defers out of this initiative. It is measuring a denominator that this cycle cannot produce.
Open Question #1 worries about *how* to measure it without violating R5, but never notices that the number is undefined given the scope.

**Resolves it:** either pull KR1.2 out of this initiative's metric set (it belongs to whichever later initiative adds accounts), or redefine it against something the anonymous-only flow can actually vary, and state the denominator explicitly.

## Challenge 2 - The headline volume metric is trivially gameable and its target is unjustified

**Severity: blocker**
**Location:** Goals & success metrics, row "Short links created (O1/KR1.1)"; R2.

The primary success metric is "1000 short links created (web + API) by end of 2026-Q3," baseline 0.
R2 guarantees "a public HTTP API endpoint that requires no authentication credentials." A single shell loop against that endpoint produces 1000 links in under a minute, at zero cost, from the team itself or anyone else. The metric measures *machine-generatable activity*, not adoption, retention, or that any human found the tool useful.
The comment on the metrics block says "Baselines are taken verbatim" from the OKRs, but nothing in the PRD justifies why 1000 (not 100, not 100000) indicates the wedge is working, nor whether these must be *distinct creators* or *resolved-at-least-once* links. As written, the do-nothing outcome and the success outcome are indistinguishable if one person scripts it.
This is not a nitpick: the entire gate rests on whether the metrics measure the goal, and this one measures the easiest possible proxy.

**Resolves it:** define the metric in terms that resist self-generation (e.g. links that were both created and independently resolved, or distinct creation sources within R5 limits) and state where the 1000 figure's threshold comes from.

## Challenge 3 - R7's durability guarantee is untestable, undecided, and contradicted by the self-hosted model

**Severity: blocker**
**Location:** R7; Open Question #7; R6; User flows > Failure paths ("Self-hosted instance offline"); Context ("the risk the link quietly rots").

R7 asserts a firm guarantee: "Once created, a short link keeps resolving to its destination for its stated lifetime and never silently expires or changes."
Three problems stack:
1. **Untestable as written.** "Its stated lifetime" is never defined anywhere in the PRD. An engineer cannot test "keeps resolving for its stated lifetime" without knowing the lifetime, and cannot know it because...
2. **...it is an open question.** Open Question #7 asks whether the guarantee is "forever" or "configurable expiry" and calls it "a product decision stage 4 can design to." So R7 is written as a settled requirement on top of an admittedly unsettled policy. Two engineers will build different expiry behaviors and both can claim R7 compliance.
3. **Contradicted by the architecture.** The Context frames link rot as one of the three core problems shrnk exists to fix. But R6 makes the service self-hosted with "no dependency on a shrnk-operated backend," and the failure path concedes "Self-hosted instance offline: only that operator's links are affected." A self-hoster who shuts down their box rots every link they ever created, which is exactly the failure the product claims to prevent. The anti-rot promise and the self-hosting promise are in direct tension, and the PRD never reconciles them.

**Resolves it:** decide the durability policy before this gate (resolve OQ#7), define "stated lifetime" as a concrete default, and state honestly that durability is per-instance so the anti-rot claim is scoped to the operator's uptime, not guaranteed by shrnk.

## Challenge 4 - R9 cannot prove the R5 negative, and R5's scope excludes the most likely leak

**Severity: blocker**
**Location:** R5; R9; Goals metric "No-clicker-tracking verified (O2/KR2.2)"; Open Question #5.

R9 makes an automated test suite "the engine for O2/KR2.2" and says it "fails if clicker-identifying data is collected." A test suite structurally cannot prove the absence of tracking; it can only check the vectors someone thought to write. Passing R9 while leaking is easy: R5 enumerates "no stored client IP, no tracking cookies, no device or browser fingerprint," but a standard reverse proxy, load balancer, or CDN in front of the service logs client IPs *by default*, outside the application code the test suite exercises. An engineer can ship a green R9 suite on top of an nginx access log that records every clicker's IP and honestly claim compliance, because R5 never says whether the guarantee covers infrastructure and deployment logs or only application storage.
Compounding it: the KR2.2 target is "automated test suite green AND one published audit," but who audits? A self-commissioned, self-published audit proves nothing to the skeptical privacy user this product is for. Open Question #5 even asks "how is 'provable' demonstrated to a user?" and leaves it open, while the metric already claims provability as achievable.

**Resolves it:** state explicitly that R5 covers the full deployment surface (proxies, CDN, host logs), not just app storage; reframe R9 as necessary-not-sufficient evidence; and define what independence the KR2.2 audit requires before calling anything "provable."

## Challenge 5 - The adoption theory relies on the wrong actor, and the PRD's own evidence says so

**Severity: concern**
**Location:** Target users #1; Open Question #3; Context.

The product's differentiating value (no clicker tracking) accrues to the person *clicking* a link. But the person who *chooses shrnk over bit.ly* is the *creator*. These are different people, and the PRD's own research verdict admits the gap: for segment 1 the refusal of mainstream shorteners is "supported with a caveat (medium confidence): the evidence leans toward not wanting to *be tracked as a clicker* more than creators *refusing to make* bit.ly links, which is the exact claim." Open Question #3 restates this bluntly: "No direct evidence that link *creators* refuse mainstream shorteners on principle."
So the adoption engine (creators switching) rests on the least-supported assumption, while the demonstrated demand (clickers disliking tracking) belongs to a party who does not pick the tool. The Target-users section names segment 1 as primary anyway, which quietly assumes the conclusion the evidence does not reach.

**Resolves it:** either surface a creator-side reason to switch that the evidence supports, or downgrade segment 1's confidence in the target-user framing and let the smoke test (OQ#4) settle it before build.

## Challenge 6 - The requirement set makes the hosted service unrunnable safely, and this is parked, not resolved

**Severity: concern**
**Location:** R2, R3, R5 together; Open Question #6; Risks ("Abuse, medium/high").

Individually R2 (no-auth API), R3 (no account), and R5 (no IP, no per-clicker data) are consistent. Jointly they remove every standard lever for stopping abuse: an open, anonymous, no-IP endpoint is an ideal spam and malware-redirect relay, and the PRD acknowledges this ("an open hosted instance could become a spam or malware relay"). The problem is that this is filed as Open Question #6 ("What abuse controls are acceptable within the no-tracking guarantee?") and left unresolved, yet R2/R3/R5 are firm requirements that a stage-4 build would implement first. Whoever builds R2 will ship the relay before anyone answers whether rate-limiting is even permitted within R5. A hosted launch with no answer here is a reputational and possibly legal hazard for exactly the trust-based brand the wedge depends on.

**Resolves it:** resolve OQ#6 to at least a minimum viable abuse posture (e.g. what non-identifying signals R5 does permit) before the gate passes, rather than after the endpoint exists.

## Challenge 7 - Kill is nominally on the table but operationally deferred past the point of no return

**Severity: concern**
**Location:** Open Question #4; Dependencies & risks > Risks (Demand, Sentiment, Differentiation); Open Question #5.

Credit where due: the PRD carries three kill criteria forward with concrete thresholds (e.g. "fewer than 50 email signups AND fewer than 25 repo watchers across the smoke-test posts in 2 weeks kills it"). That is more honest than most.
But the cheapest test that could kill this, the landing-page smoke test, has not run, and Open Question #4 leaves its *timing* undecided: "should the brief's landing-page smoke test run before or alongside the build?" If it runs "alongside," the team sinks build cost into a foundational flow whose demand gate (self-described as "quiet," "a chore, not a crisis") may fail two weeks later. The kill criterion exists on paper but is scheduled such that it may fire only after the money is spent. Meanwhile the differentiation kill (OQ#5: Chhoto already ships non-tracking self-hosted at 900 stars, and the "polish + provable + dual-segment" wedge is unvalidated) is also unresolved. A gate that lets building start before the cheapest disqualifying test runs is not honestly holding kill open.

**Resolves it:** sequence the smoke test *before* build authorization (resolve OQ#4 to "before"), and treat OQ#5's wedge validation as a gate condition, not a post-hoc mitigation.

## Challenge 8 - R8's URL contract is ambiguous, and the self-hosted metric is off-brand and inflatable

**Severity: note**
**Location:** R8, R4; Goals metric "Self-hosted instances (O2/KR2.1)".

Two smaller but real gaps:
- R8 rejects "malformed or unsupported-scheme URLs" but never defines either term. One engineer allows only `http`/`https`; another passes `ftp`, `mailto`, `javascript:`, `data:` (the last two being XSS/phishing vectors on redirect). R4 requires redirect to "the exact original URL that was submitted," which also leaves normalization/canonicalization undefined. Two engineers will build materially different validators, one of them insecure.
- The self-hosted-instances metric is measured "by opt-in telemetry or release downloads as proxy." Opt-in telemetry asks self-hosters, the segment that chose a self-hosted tool specifically to avoid phoning home, to phone home; adoption will be near zero and the number unrepresentative. "Release downloads" is inflated by CI, mirrors, and bots and does not correlate with running instances. The 200 target rests on a proxy the PRD itself hedges on.

**Resolves it:** define R8's allowed scheme set and R4's normalization rule; and pick an instance-count method that neither contradicts the no-tracking ethos nor counts downloads as installs (or mark the target as directional until one exists).

---

## Severity tally

- Blockers: 4 (Challenges 1, 2, 3, 4)
- Concerns: 3 (Challenges 5, 6, 7)
- Notes: 1 (Challenge 8)
