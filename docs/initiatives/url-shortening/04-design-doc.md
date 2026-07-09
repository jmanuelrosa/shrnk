---
initiative: "url-shortening"
stage: 4-tech-shape
status: draft
authors: ["@jmanuelrosa", "4-tech-shape"]
date: "2026-07-09"
sources: ["02-prd.md"]
---

# Design doc: URL shortening

## Context

The PRD ([02-prd.md](02-prd.md)) asks for the foundational paste-to-short flow: anonymous web and API link creation (R1-R3, `02-prd.md:56-58`), faithful redirects (R4, `02-prd.md:59`), a non-tracking guarantee covering the full documented deployment surface (R5, `02-prd.md:60`), third-party deployability (R6, `02-prd.md:61`), link durability with no silent expiry (R7, `02-prd.md:62`), strict http/https-only validation (R8, `02-prd.md:63`), and an automated non-tracking test suite (R9, `02-prd.md:64`).
A minimum abuse posture must exist before the hosted no-auth API ships, restricted to non-identifying aggregate signals (`02-prd.md:100`, `02-prd.md:107`).

The codebase reality: this repo is greenfield.
It contains only docs (strategy, brief, research, PRD) and no source, lockfile, or config; there is no existing stack, contract idiom, or data layer to conform to.
Stack choices were therefore put to the owner rather than assumed, per this stage's rules.
The owner chose: TypeScript on the Bun runtime, SQLite for storage, a VPS with Caddy (no CDN) for the hosted instance, and Astro for the web UI.
Strategy Bet 2 constrains the shape: a single, easy-to-run instance (container/binary) as the trust signal and growth engine (`docs/strategy/strategy.md:29-31`).
Research constrains the wedge: shrnk must win on provable non-tracking, polish, and dual-segment reach, not on being the first non-tracking shortener (`01-research/summary.md:17`, Chhoto at `01-research/summary.md:27`).

Stack feasibility was verified against current upstream docs on 2026-07-09, since no code exists here to cite:

- Astro officially documents running under Bun, with a caution that integrations may have rough edges (docs.astro.build recipe "Use Bun with Astro"; Bun guide "Build an app with Astro and Bun", `bunx --bun astro dev`).
- Astro pre-renders everything by default; on-demand rendering (SSR) requires an adapter, and the official adapters are Node.js, Netlify, Vercel, and Cloudflare only. A Bun SSR adapter exists only as community work (docs.astro.build "On-demand rendering").
- Bun natively implements SQLite via the built-in `bun:sqlite` module: synchronous, prepared statements, transactions, zero external dependency (bun.com docs "SQLite").
- `bun build --compile` produces single-file executables (bun.com docs "Single-file executable").

## Technical goals & non-goals

**Goals** (design targets, not measured baselines):

1. **Zero clicker-identifying bytes at rest or in logs, provable by test.** The R9 suite (design below) must be able to fail the build if any client IP, user agent, cookie, or per-click referrer is persisted or logged anywhere in the documented stack.
2. **Minimal audit surface on the privacy-critical path.** The code a skeptical self-hoster must read to trust the R5 claim (redirect handling + persistence) should be a few hundred lines with zero third-party packages in that path.
3. **One artifact, one process.** A single container image (and `bun run` from source) runs the whole service, per Bet 2 (`docs/strategy/strategy.md:29`). No sidecar services, no external database.
4. **Cheap to operate.** Target a small single VPS: SQLite write volume for a shortener at KR1.1 scale (1000 links, `02-prd.md:27`) is trivial; the design must not require more than one node.
5. **Boring failure modes.** Unknown code returns a uniform 404; disabled (taken-down) code returns 410; the service degrades by refusing creations before it ever degrades resolves (R7 durability bias).

**Technical non-goals** (beyond the PRD's R# set or explicitly fenced off):

- Horizontal scaling, multi-node coordination, or read replicas.
- Pluggable storage backends (SQLite only; a Postgres option was rejected, see Alternatives).
- Admin web UI; administration is a CLI on the host.
- Link preview/inspection endpoint, QR codes, custom aliases, custom domains (PRD Non-goal 4, `02-prd.md:38`).
- Accounts of any kind (PRD Non-goal 5, `02-prd.md:39`).
- Any telemetry or phone-home, even opt-in, in this cut; the KR2.1 instance-count method stays Open Question #5 (`02-prd.md:92`) and nothing here forecloses it.
- Live fetching/scanning of destination content (list-based checks only in v1; see Security).

## Proposed approach

One Bun process, three layers, one image:

```
┌─ Caddy (hosted deployment only: TLS, access logs OFF) ─┐
│                                                        │
│   ┌─ Bun server (src/server, Bun.serve) ────────────┐  │
│   │  GET  /{code}     -> redirect  (hot path)       │  │
│   │  POST /api/links  -> create                     │  │
│   │  GET  /healthz    -> liveness                   │  │
│   │  static files     -> Astro build output (web UI)│  │
│   │  ┌─ db layer (bun:sqlite) ── shrnk.db (1 file) ─┤  │
│   └──┴───────────────────────────────────────────────┘ │
└────────────────────────────────────────────────────────┘
```

**1. Core server (Bun, no framework).**
A hand-rolled router over `Bun.serve` handles the redirect hot path, the creation API, health, and static file serving of the built UI.
No HTTP framework and no third-party packages sit on the request path; this is deliberate (technical goal 2): the whole R5-relevant surface stays small enough to read in one sitting, which research says is the wedge ("provably non-tracking", `01-research/summary.md:17`).
The server never sets cookies, never reads `X-Forwarded-For` into anything persistent, and emits no per-request logs by default (error-level only, with URL and header values scrubbed).

**2. Persistence (bun:sqlite).**
The built-in driver means the storage layer adds zero dependencies.
One `links` table (schema below), WAL mode, a `migrations` table with numbered SQL files applied at boot.
The only write on the redirect path is a single atomic `UPDATE links SET hit_count = hit_count + 1`, satisfying the PRD's aggregate-only rule (R5, `02-prd.md:60`).
Deliberately absent columns: client IP, user agent, referrer, per-hit timestamps.
Even a `last_resolved_at` column is excluded: on a low-traffic self-hosted instance a single timestamp can identify an individual click, which fails the spirit of R5.
`hit_count` alone satisfies the "resolved at least once" metric qualifier (`02-prd.md:27`).

**3. Web UI (Astro, static output).**
The UI is one page: paste URL, submit, copy short link, plus error states (R1, `02-prd.md:56`).
Astro runs in its default fully-prerendered mode; the build emits static assets the Bun server serves.
No SSR adapter is used at all, which sidesteps the fact that Astro has no official Bun adapter (verified above) and keeps Astro's "rough edges under Bun" caution away from the runtime request path: Astro is a build-time tool here, not a server.
Form submission is a `fetch` to `POST /api/links` with a no-JS fallback: the endpoint content-negotiates and returns a minimal server-rendered HTML result page for `Accept: text/html` form posts, so R1 works with JavaScript disabled (the privacy-conscious segment disproportionately runs blockers, `docs/strategy/strategy.md:57`).

**4. Short codes.**
Codes are 7 characters of base58 (no `0OIl` ambiguity) from a CSPRNG, giving a ~2.2e12 space: sparse enough that enumeration/scraping is impractical at KR1.1 scale, and collision handling is a bounded retry on the primary-key insert.
Same URL submitted twice yields different codes on purpose (no dedupe); see Alternatives for the privacy reasoning.

**5. Redirect semantics.**
`GET /{code}` returns `301 Moved Permanently` (permanent is semantically honest given R7's never-changes guarantee, `02-prd.md:62`) with:

- `Location`: the stored URL, unchanged beyond the canonicalization R4 permits (`02-prd.md:59`), applied once at creation time so resolve is a pure lookup.
- `Cache-Control: public, max-age=86400`: caching keeps repeat clicks off the server entirely (a privacy and durability win), while the 24h bound keeps abuse takedowns effective; an unbounded permanent cache would let a malicious link outlive its 410 takedown in clients that cached it.
- `Referrer-Policy: no-referrer`: the destination site never learns the click came through a shrnk link, extending clicker protection downstream of the service itself.

Unknown code: uniform 404. Disabled code (abuse takedown): 410 with a static explanation page. Expired code (only if the creator opted in): 410.

**6. Validation (R8).**
At creation: parse with the WHATWG `URL` parser; accept only `http:` and `https:` schemes; reject everything else (`javascript:`, `data:`, `ftp:`, `mailto:`, malformed) with a structured 400 (`02-prd.md:63`).
Additional shape rules: max URL length (config, default 2048), no userinfo (`user:pass@`) in the destination (credential-phishing smell), and destination host must not be the instance's own `BASE_URL` host (prevents self-referential redirect loops).
Canonicalization per R4 (scheme/host lowercasing, percent-encoding) happens here, once, and the canonical form is what is stored and later served verbatim.

**7. Abuse posture (launch gate for hosted R2, per `02-prd.md:107`).**
Everything below is aggregate and non-identifying, matching the red-team resolution that only R5-compatible signals are permitted (`02-prd.md:100`):

- **Global rate limit on creation** (web + API): an instance-wide token bucket in memory, config-driven (default e.g. 30 creates/minute sustained, burst 60). Not per-IP; see Alternatives. Exceeding it returns 429 with `Retry-After`. Resolves are never rate limited (R7 bias).
- **Destination deny/allow lists**: file-based lists of domains/patterns loaded from config paths, checked at creation. Operators bring their own; the hosted instance subscribes to published feeds (URLhaus/OpenPhish-style) refreshed on a timer. Checks are against downloaded lists, never live per-URL fetches (no SSRF surface, see Security).
- **Takedown path**: an `shrnk admin disable <code> --reason <r>` CLI (a Bun script run on the host against the DB file) flips `disabled_at`, turning the link into a 410. The hosted instance documents an abuse-report contact and a takedown runbook; the runbook is exercised before R2 launch.
- **Creation freeze switch**: `CREATES_ENABLED=false` env flag stops all creation while resolves continue, the emergency posture that honors R7 while an abuse wave is handled.
- **Payload hygiene**: request body size cap, JSON-only API parsing, and the R8 validation rules above.

**8. Configuration.**
Twelve-factor env vars, no hardcoded values: `PORT`, `BASE_URL`, `DATABASE_PATH`, `CREATES_ENABLED`, `API_ENABLED`, `RATE_LIMIT_CREATES_PER_MIN`, `RATE_LIMIT_BURST`, `MAX_URL_LENGTH`, `DENYLIST_PATHS`, `ALLOWLIST_PATHS`, `METRICS_ENABLED`.
`API_ENABLED` exists so the hosted instance can ship R1 (web) before R2 (API), matching the PRD's sequencing gate (`02-prd.md:106-107`).

**9. Non-tracking test suite (R9).**
Four layers, all CI-blocking, honest about the necessary-not-sufficient framing (`02-prd.md:64`):

1. **Schema conformance**: introspect `sqlite_master` and assert the column set is exactly the allowlist below; any new column fails until the allowlist (and thus a reviewed privacy decision) changes.
2. **Black-box marker test**: drive create + redirect through the real server with distinctive marker values in the client IP header, `User-Agent`, `Referer`, and `Cookie`; then byte-scan the entire SQLite file (and WAL) and all emitted logs asserting no marker appears, and assert no response anywhere carries `Set-Cookie`.
3. **Header contract**: assert `Referrer-Policy: no-referrer` and the bounded `Cache-Control` on every redirect.
4. **Deployment-surface test**: `docker compose up` the repo's shipped compose file (app + Caddy with the repo's Caddyfile), run the marker test through Caddy, and assert Caddy writes no access log and no marker appears in any container output. This is what extends the claim from "application-level" to "documented deployment surface" (R5, `02-prd.md:60`); the independent audit KR2.2 requires (`docs/strategy/okrs.md:25`) audits these same artifacts.

**10. Distribution (R6).**
Published artifacts: source (this repo), a multi-arch container image (`oven/bun`-based, amd64+arm64), a `docker-compose.yml` with the Caddy pairing, the Caddyfile with logging off, and a self-host guide.
The container is the primary artifact and satisfies Bet 2's "container/binary" (`docs/strategy/strategy.md:29`).
A `bun build --compile` single executable is feasible per Bun's docs but embedding Astro's static assets in it is unproven here; it is a stretch artifact, not a launch promise.

**11. Observability (aggregate only).**
`GET /healthz` for liveness.
Optional env-gated `GET /metrics` (Prometheus text format) exposing only instance-level counters: links created, resolves served, 4xx/5xx counts, rate-limit rejections.
No per-link and no per-client dimensions, so the metrics endpoint cannot become a tracking side channel.
A public, human-readable stats line on the homepage (total links, total resolves) doubles as a transparency signal and is KR1.1's measurement source (`02-prd.md:27`).

**12. Repo layout.**

```
src/
  server/        # Bun.serve entry, router, redirect + api handlers, rate limiter, abuse checks
  db/            # bun:sqlite wrapper, migrations/NNNN_*.sql
  admin/         # takedown/inspect CLI (bun scripts)
web/             # Astro project; builds to static assets the server serves
test/            # unit + the R9 suite (schema, marker, header, deployment layers)
deploy/          # Dockerfile, docker-compose.yml, Caddyfile, self-host guide
```

Dev workflow: `bun run dev` starts the server; the Astro dev server proxies `/api` and `/{code}` to it, so the UI iterates with hot reload while the request path stays real.

## Alternatives considered

### Runtime: chose TypeScript on Bun over Go or Rust

- **Rejected**: Go (recommended in the stack interview for its single-static-binary fit with Bet 2) and Rust (Chhoto's choice, `01-research/summary.md:27`).
- **Why**: owner decision at the stage-4 stack interview on 2026-07-09, weighing personal velocity in TypeScript above the marginally stronger binary/audit story of Go or Rust. The design compensates for the weaker points: the container (not a binary) is the primary Bet 2 artifact, and the no-framework core keeps the audit surface small despite the larger runtime. The residual risk (Bun runtime bugs are shrnk's bugs on the R5 path) is carried in Risks.

### Persistence: chose embedded SQLite (bun:sqlite) over Postgres or a pluggable layer

- **Rejected**: PostgreSQL; also rejected a pluggable SQLite+Postgres layer (what Shlink/Kutt offer).
- **Why**: a second container fights the easy-to-run wedge the research says shrnk must win on (`01-research/summary.md:35`), and pluggability roughly doubles the storage test and abuse surface for zero Q3 benefit at a 1000-link target (`02-prd.md:27`). `bun:sqlite` is built into the chosen runtime, so the entire persistence layer adds no dependencies to audit. Single-writer SQLite is a non-issue at this write volume. Owner confirmed at the stack interview.

### Serving architecture: chose Astro-as-static-build + framework-free Bun core over Astro SSR owning the request path

- **Rejected**: a single Astro SSR app (community Bun adapter, or the official Node adapter run under Bun) serving pages, API endpoints, and the redirect route; also rejected a split deployment (static site host + separate API service).
- **Why rejected SSR**: Astro has no official Bun adapter (verified against docs.astro.build on 2026-07-09), so SSR-on-Bun means betting the R5-critical hot path on community adapter maintenance plus Astro's own "rough edges under Bun" caution; it also puts a whole framework between an auditor and the redirect handler, directly against technical goal 2. Astro's strongest mode is the static default; the UI is one form and needs nothing more.
- **Why rejected the split**: two deployables breaks Bet 2's single-instance promise (`docs/strategy/strategy.md:29`) and doubles the self-hoster's setup and audit work.

### Short codes: chose random base58 over sequential IDs or hash-based dedupe

- **Rejected**: sequential auto-increment IDs encoded to base62; content-hash codes that dedupe identical URLs.
- **Why rejected sequential**: enumerable (a scraper walks every link ever created, turning a private-by-obscurity code into a public index) and leaks creation volume, both bad for a privacy brand.
- **Why rejected dedupe**: same-URL-same-code lets anyone probe whether a given URL has already been shortened (an information leak about creators) and silently links unrelated creators to one code, entangling takedowns (one creator's abuse report kills another creator's link).

### Redirect status: chose 301 with bounded cache over 302/307 count-every-click

- **Rejected**: `302 Found` (or `307`) so every click hits the server and counts precisely.
- **Why**: per-click precision is an anti-goal, not a requirement; KR1.1 only needs "resolved at least once" (`02-prd.md:27`), which the first uncached hit records. Client-side caching keeps repeat clicks off the wire entirely, the strongest possible form of "we don't see your clicks", and improves resolve durability during instance blips. The 24h `max-age` bound (rather than an unbounded permanent cache) preserves takedown effectiveness; that trade-off is the reason the cache is not infinite despite the 301.

### Abuse controls: chose aggregate-only (global rate limit + lists + takedown) over per-IP limiting, CAPTCHA, or accounts

- **Rejected**: per-IP rate limiting (even ephemeral, in-memory only); CAPTCHA on creation; requiring accounts for the API.
- **Why rejected per-IP**: the red-team resolution restricts the posture to non-identifying aggregate signals with no per-creator identity (`02-prd.md:100`); even RAM-only IP buckets make the "we never process who you are into a decision" claim fuzzier for an auditor, and the whole wedge is provability (`01-research/summary.md:17`).
- **Why rejected CAPTCHA**: mainstream CAPTCHAs are third-party trackers (ironic for the brand) and add friction against Bet 3 (`docs/strategy/strategy.md:35`).
- **Why rejected accounts**: PRD Non-goal 5 (`02-prd.md:39`).
- **Cost accepted**: a global limit lets one abuser starve all creators of a hosted instance until the freeze/deny tooling reacts; carried in Risks.

### Hosted deployment: chose single VPS + Caddy (logs off, no CDN) over PaaS or Cloudflare-fronted

- **Rejected**: Fly.io-style PaaS; Cloudflare in front.
- **Why**: R5 explicitly covers every reverse proxy, LB, and CDN in the documented deployment (`02-prd.md:60`). A PaaS edge or Cloudflare terminates TLS and logs client IPs outside shrnk's control, reducing the claim to "trust the platform", which is exactly the unprovable posture research faults competitors for (`01-research/summary.md:25`). On a VPS, the entire surface (Caddyfile with access logs disabled) is shipped in-repo and auditable. Owner confirmed at the stack interview. Cost accepted: weakest DDoS story; carried in Risks.

### Dependency policy on the request path: chose zero third-party packages over a Bun-native framework (Hono, Elysia)

- **Rejected**: Hono or Elysia for routing/middleware ergonomics.
- **Why**: the router needed here is four routes; a framework's convenience does not pay for the transitive dependency tree an auditor must clear on the R5 path. Astro and dev/test tooling are build-time dependencies only, which is the dependency budget this design spends deliberately.

## Data & API sketch

No contract idiom exists in this greenfield repo; the API is sketched REST-over-JSON and the schema as SQLite DDL, which stage 5 stories will treat as the contract source.

**Schema** (`src/db/migrations/0001_links.sql`):

```sql
CREATE TABLE links (
  code            TEXT PRIMARY KEY,           -- 7-char base58, CSPRNG
  target_url      TEXT NOT NULL,              -- canonicalized per R4 at creation
  created_at      TEXT NOT NULL,              -- ISO 8601 UTC, creation event only
  expires_at      TEXT,                       -- NULL = never (R7 default); creator opt-in only
  hit_count       INTEGER NOT NULL DEFAULT 0, -- the ONLY usage datum (R5)
  disabled_at     TEXT,                       -- abuse takedown -> 410
  disabled_reason TEXT
);

CREATE TABLE migrations (
  id         INTEGER PRIMARY KEY,
  applied_at TEXT NOT NULL
);
```

The column allowlist above is duplicated as a constant in the R9 schema-conformance test; adding any column is a privacy decision that fails CI until reviewed.

**Endpoints**:

| Method & path | Request | Success | Errors |
|---|---|---|---|
| `POST /api/links` | `{"url": "https://...", "expiresAt": "2027-01-01T00:00:00Z"?}` (JSON) or form-encoded `url=` (no-JS fallback) | `201 {"code","shortUrl","targetUrl","expiresAt":null}`; HTML result page when negotiated | `400 {"error","reason"}` invalid/denied URL (R8); `429` + `Retry-After` rate limited; `503` creates frozen |
| `GET /{code}` | - | `301`, `Location`, `Cache-Control: public, max-age=86400`, `Referrer-Policy: no-referrer` | `404` unknown (uniform); `410` disabled or expired |
| `GET /healthz` | - | `200 {"status":"ok"}` | - |
| `GET /metrics` | env-gated | Prometheus text, instance-level counters only | `404` when disabled |
| `GET /` | - | static Astro page (creation form, transparency stats line) | - |

Web UI creation (R1) calls the same `POST /api/links`; there is exactly one creation code path, so the web/API metric split for KR1.1 comes from a `via` field... it does not: adding a `via` column is creator metadata the schema allowlist forbids. KR1.1 counts links in aggregate (web + API combined), which is how the KR is worded (`02-prd.md:27`).

**Admin CLI** (host-side, not HTTP): `bun run admin disable <code> --reason <text>`, `bun run admin inspect <code>`, `bun run admin stats`.

## Security & privacy considerations

**Data touched.**
Destination URLs (creator-submitted), short codes, creation timestamps, aggregate hit counts.
No clicker data exists by design (R5); the deliberate-absence list and its enforcement are in Proposed approach items 2 and 9.
Residual PII vector: creators sometimes shorten URLs containing tokens or personal data in query strings; anyone with the code reaches that URL.
Mitigation: documented caveat in the UI/docs ("links are public to anyone who has the code"), and DB backups are treated as sensitive (they contain target URLs) even though they contain no clicker data.

**Access model.**
Creation is anonymous and unauthenticated on purpose (R2/R3).
There is no privileged HTTP surface at all: admin actions are host-shell-only CLI, so there is no admin login to phish, brute-force, or session-fixate.
Because the service sets no cookies anywhere, there is no ambient authority, and CSRF is structurally impossible rather than mitigated.

**Threats argued**:

- **Phishing/malware relay** (the PRD's high-impact abuse risk, `02-prd.md:117`): an anonymous shortener is an attractive cloak for bad destinations. Mitigations: deny/allow lists and feeds at creation, global creation rate limit, 410 takedown with exercised runbook, bounded redirect cache so takedowns propagate within 24h, and the creation freeze switch. Accepted residual: determined abusers rotate domains faster than feeds; the runbook plus freeze switch is the backstop, and R2 does not launch until this posture is verified (`02-prd.md:107`).
- **Open redirect**: shrnk is an open redirector by definition of the product; the mitigations are exactly the abuse posture above plus R8's scheme restriction so the redirect can never execute script (`javascript:`/`data:` rejected at creation, `02-prd.md:63`).
- **XSS**: submitted URLs are re-displayed (result page, admin inspect). All output is context-escaped; pages ship a strict CSP (`default-src 'self'`; no inline script beyond the hashed copy-to-clipboard snippet); the no-JS fallback page contains no script at all.
- **Enumeration/scraping**: 7-char CSPRNG base58 codes make the space sparse (~2.2e12) so walking it is impractical; 404s are uniform and unthrottled reads are cheap, so enumeration yields nothing but noise.
- **SSRF**: none by construction in v1; the service never fetches creator-submitted URLs (list-based abuse checks only, Proposed approach item 7). This is a load-bearing reason the live-scanning alternative was deferred.
- **SQL injection**: all queries are prepared statements via `bun:sqlite`; no string-built SQL.
- **DoS**: body-size caps, the global creation limiter, and Caddy connection limits; resolves are a single indexed read plus one counter update, and the 24h client cache absorbs repeat traffic. Accepted residual: a VPS without a CDN eats volumetric floods; carried in Risks as the cost of the provable-R5 hosting choice.
- **Supply chain**: zero runtime third-party packages on the request path; Astro and test tooling run at build time only; the lockfile pins them and CI builds from it.

**Transport & headers.**
Caddy terminates TLS with HSTS; the app sets `Referrer-Policy: no-referrer`, CSP, `X-Content-Type-Options: nosniff` on pages; no `Set-Cookie` header exists in the codebase (asserted by the R9 suite).

## Rollout & rollback

**Sequencing** (the PRD's build gate is upstream of all of this: the smoke test must pass before build is authorized, `02-prd.md:106`):

1. **Repo public + CI from first commit.** The R9 suite layers land with the first server code, not after; "provably non-tracking" is only credible if the proof predates the audience (KR2.2, `docs/strategy/okrs.md:25`).
2. **Self-host artifacts ship first (R6).** Container image, compose file, Caddyfile, self-host guide. This ships value to segment 2 with zero hosted-abuse exposure.
3. **Hosted instance, web-only (R1).** VPS + Caddy, `API_ENABLED=false`. Observe: transparency stats, aggregate metrics, error rates.
4. **Hosted API on (R2)** only after the abuse-posture checklist passes: rate limiter live-verified, feeds wired and refreshing, takedown runbook exercised end-to-end on a canary link, freeze switch tested. This operationalizes the PRD's launch gate (`02-prd.md:107`).

**Observing it work**: R9 suite green in CI on every commit; post-deploy canary (create a link, resolve it through Caddy, verify 301 + headers + count increment, verify no new log bytes); aggregate metrics watched for creation spikes (abuse signal) and 5xx.

**Rollback**:

- **App**: images are tag-pinned; rollback is redeploying the previous tag. No state lives in the container.
- **Data**: the database is one SQLite file. Every deploy snapshots it first (`sqlite3 .backup` to an off-host copy); restore = stop, replace file, start. Bounded loss is acceptable at this write volume.
- **Migrations**: additive-only policy in this initiative (new columns/tables require the R9 allowlist change anyway); a bad migration rolls back by restoring the pre-deploy snapshot.
- **Abuse emergency**: `CREATES_ENABLED=false` freezes creation while resolves continue, honoring R7 while the incident is handled; full stop is the last resort because it breaks the durability promise for the outage window.

## Risks & estimation ranges

**Risks** (beyond the PRD's product risks, which stand):

- **Bun-runtime maturity on the R5 path** (likelihood medium, impact medium). Astro's own docs caution about rough edges under Bun, and the runtime is younger than Node. Contained by using Astro only at build time and zero frameworks at runtime, so the exposed surface is `Bun.serve` + `bun:sqlite`; both are core, heavily-used APIs. Fallback documented: the server code avoids Bun-only APIs beyond these two, keeping a port to Node+better-sqlite3 a bounded rewrite if a blocking runtime defect appears.
- **Global-rate-limit griefing** (medium, medium). One abuser can exhaust the instance-wide creation budget and lock out legitimate creators on the hosted instance. Accepted as the price of the aggregate-only posture (`02-prd.md:100`); the freeze switch and deny lists are the response, and self-hosters are unaffected.
- **VPS DDoS exposure** (low-medium, medium). No CDN by design (R5). Resolves are cheap and client-cached; a volumetric flood still saturates the pipe. Response is provider-level filtering and the freeze switch; accepted for Q3 scale.
- **Independent audit availability** (medium, low for this initiative). KR2.2 needs an auditor independent of the maintainers (`02-prd.md:29`); this design makes the artifact auditable but cannot produce the auditor. Owned outside this design as part of KR2.2.

**Estimation** (solo builder, part-time cadence; confidence medium, ranges driven mostly by integration and hardening, not core logic):

| Slice | Range | What drives the spread |
|---|---|---|
| Core service: schema, migrations, create, redirect, validation, unit tests | 1-2 weeks | R4 canonicalization edge cases; no-JS content negotiation |
| Web UI: Astro page, error states, polish | 0.5-1 week | "Polished" is the wedge, so design iteration, not code, drives this |
| Abuse posture: limiter, lists + feed refresh, admin CLI, runbook | 1-2 weeks | Feed format/refresh handling; runbook rehearsal |
| R9 suite all four layers + deploy artifacts + self-host guide | 1-2 weeks | The compose/Caddy deployment-surface test is the novel, fiddly part |
| **Total** | **3.5-7 weeks** | Upper end if Bun/Astro rough edges or feed integration bite |

## ADR index

<!-- Filled by adr-scribe: one row per extracted decision. -->

| ADR | Title | Status |
|---|---|---|
| [ADR-0001](04-adr/0001-runtime-typescript-on-bun.md) | Runtime: TypeScript on Bun over Go or Rust | proposed |
| [ADR-0002](04-adr/0002-persistence-embedded-sqlite.md) | Persistence: embedded SQLite over Postgres or a pluggable layer | proposed |
| [ADR-0003](04-adr/0003-serving-astro-static-build-framework-free-bun-core.md) | Serving architecture: Astro static build plus framework-free Bun core over Astro SSR | proposed |
| [ADR-0004](04-adr/0004-short-codes-random-base58.md) | Short codes: random base58 over sequential IDs or hash-based dedupe | proposed |
| [ADR-0005](04-adr/0005-redirect-status-301-bounded-cache.md) | Redirect status: 301 with bounded cache over 302/307 count-every-click | proposed |
| [ADR-0006](04-adr/0006-abuse-controls-aggregate-only.md) | Abuse controls: aggregate-only over per-IP, CAPTCHA, or accounts | proposed |
| [ADR-0007](04-adr/0007-hosted-deployment-single-vps-caddy.md) | Hosted deployment: single VPS plus Caddy (logs off, no CDN) over PaaS or Cloudflare-fronted | proposed |
| [ADR-0008](04-adr/0008-request-path-zero-third-party-dependencies.md) | Request-path dependency policy: zero third-party packages over a Bun-native framework | proposed |
