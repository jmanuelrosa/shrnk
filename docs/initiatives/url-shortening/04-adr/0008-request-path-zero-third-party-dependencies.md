# ADR-0008: Request-path dependency policy: zero third-party packages over a Bun-native framework

<!-- Immutable once accepted. The only permitted later edit is flipping Status to superseded-by-NNNN. -->

- **Status**: proposed
- **Initiative**: url-shortening
- **Date**: 2026-07-09

## Context

Technical goal 2 wants the R5-relevant surface (redirect handling plus persistence) to stay a few hundred lines with zero third-party packages so a skeptical self-hoster can read it in one sitting, which research says is the wedge (`01-research/summary.md:17`).
The router needed here is four routes (`GET /{code}`, `POST /api/links`, `GET /healthz`, static files, plus env-gated `/metrics` and `/`).
The real trade-off: Hono or Elysia would give routing and middleware ergonomics, but their convenience does not pay for the transitive dependency tree an auditor must clear on the R5 path.

## Decision

We will run zero third-party packages on the request path, hand-rolling the router over `Bun.serve`, and spend the dependency budget only on build-time and test tooling (Astro plus dev and test tools); no Bun-native framework such as Hono or Elysia is adopted.

## Consequences

- **Positive**: an auditor clearing the R5 path has no transitive dependency tree to review (Security: zero runtime third-party packages on the request path); the lockfile pins only build and test tooling and CI builds from it; the privacy-critical surface stays small (technical goal 2).
- **Negative**: routing, content negotiation, body-size caps, and rate limiting are all hand-maintained rather than provided by a framework; framework ergonomics and community middleware are unavailable; the maintenance burden of the router falls entirely on the project.
