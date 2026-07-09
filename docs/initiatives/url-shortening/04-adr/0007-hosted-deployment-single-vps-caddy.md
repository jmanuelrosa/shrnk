# ADR-0007: Hosted deployment: single VPS plus Caddy (logs off, no CDN) over PaaS or Cloudflare-fronted

<!-- Immutable once accepted. The only permitted later edit is flipping Status to superseded-by-NNNN. -->

- **Status**: proposed
- **Initiative**: url-shortening
- **Date**: 2026-07-09

## Context

R5 explicitly covers every reverse proxy, load balancer, and CDN in the documented deployment (`02-prd.md:60`), and research faults competitors for the unprovable "trust the platform" posture (`01-research/summary.md:25`).
The independent audit KR2.2 requires (`docs/strategy/okrs.md:25`) needs the whole deployment surface to be auditable artifacts, not an opaque platform edge.
The real trade-off: a Fly.io-style PaaS or a Cloudflare front would give a stronger DDoS story and edge conveniences, but each terminates TLS and logs client IPs outside shrnk's control, reducing the R5 claim to "trust the platform".

## Decision

We will host the reference instance on a single VPS fronted by Caddy with access logs disabled and no CDN, shipping the entire edge surface (the Caddyfile) in-repo so it is auditable; the owner (@jmanuelrosa) confirmed this at the stack interview.

## Consequences

- **Positive**: the whole deployment surface (Caddy with access logs off) is shipped in-repo and auditable, so the R5 claim extends to the documented deployment rather than reducing to "trust the platform"; the R9 deployment-surface test can drive the marker test through the shipped Caddyfile, and KR2.2's independent audit audits these same artifacts.
- **Negative**: this is the weakest DDoS story of the options, since a VPS without a CDN eats volumetric floods (Risks: VPS DDoS exposure, likelihood low-medium, impact medium), mitigated only by provider-level filtering, cheap client-cached resolves, and the freeze switch; no PaaS or edge conveniences (managed TLS scaling, global anycast) are available. Accepted as the cost of the provable-R5 hosting choice.
