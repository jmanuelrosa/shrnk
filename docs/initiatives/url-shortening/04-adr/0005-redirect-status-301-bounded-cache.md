# ADR-0005: Redirect status: 301 with bounded cache over 302/307 count-every-click

<!-- Immutable once accepted. The only permitted later edit is flipping Status to superseded-by-NNNN. -->

- **Status**: proposed
- **Initiative**: url-shortening
- **Date**: 2026-07-09

## Context

R7 guarantees a link never changes and never silently expires (`02-prd.md:62`), and R4 permits canonicalization only (`02-prd.md:59`).
KR1.1 needs only "resolved at least once" (`02-prd.md:27`), so per-click precision is an anti-goal, not a requirement.
Abuse takedowns (410) must stay effective even for links clients have cached.
The real trade-off: `302 Found` (or `307`) makes every click hit the server and count precisely, but that means the service sees every click and repeat traffic stays on the wire, against the non-tracking and durability posture.

## Decision

We will return `301 Moved Permanently` for `GET /{code}` with `Location` set to the once-canonicalized stored URL, `Cache-Control: public, max-age=86400` (a bounded 24h cache, not an unbounded permanent one), and `Referrer-Policy: no-referrer`; unknown codes return a uniform 404, and disabled or expired codes return 410.

## Consequences

- **Positive**: 301 is semantically honest given R7's never-changes guarantee; client-side caching keeps repeat clicks off the wire entirely, the strongest possible form of "we don't see your clicks" and a resolve-durability win during instance blips; the first uncached hit still records the "resolved at least once" datum via `hit_count`; `no-referrer` stops the destination site learning the click came through a shrnk link.
- **Negative**: repeat clicks within the cache window are invisible to `hit_count`, so counts undercount total clicks (accepted, since per-click precision is an anti-goal); the cache cannot be infinite, because an unbounded permanent cache would let a malicious link outlive its 410 takedown in clients that cached it, so the 24h `max-age` is a deliberate ceiling that trades away some cache benefit to keep takedowns effective.
