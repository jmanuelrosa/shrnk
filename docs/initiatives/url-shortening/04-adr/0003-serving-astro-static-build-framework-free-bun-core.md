# ADR-0003: Serving architecture: Astro static build plus framework-free Bun core over Astro SSR

<!-- Immutable once accepted. The only permitted later edit is flipping Status to superseded-by-NNNN. -->

- **Status**: proposed
- **Initiative**: url-shortening
- **Date**: 2026-07-09

## Context

The UI is one page (paste URL, submit, copy short link, plus error states) per R1 (`02-prd.md:56`).
Astro pre-renders everything by default; on-demand rendering (SSR) needs an adapter, and the official adapters are Node.js, Netlify, Vercel, and Cloudflare only, so a Bun SSR adapter exists only as community work (verified against docs.astro.build on 2026-07-09).
Technical goal 2 wants a whole framework kept off the redirect hot path so an auditor reads a few hundred lines, and Bet 2 wants a single deployable (`docs/strategy/strategy.md:29`).
The privacy-conscious segment disproportionately runs blockers, so R1 must work with JavaScript disabled (`docs/strategy/strategy.md:57`).
The real trade-off: a single Astro SSR app (community Bun adapter, or the official Node adapter run under Bun) could own pages, API, and the redirect route, and a split deployment could separate a static site host from an API service, but both put more between an auditor and the redirect handler or break the single-instance promise.

## Decision

We will run Astro in its default fully-prerendered mode as a build-time tool that emits static assets, and serve those assets plus the redirect and creation routes from a single framework-free `Bun.serve` core; Astro never sits on the request path and no SSR adapter is used, with the no-JS form post handled by content negotiation that returns a minimal server-rendered HTML result page.

## Consequences

- **Positive**: sidesteps Astro's missing official Bun adapter and keeps its "rough edges under Bun" caution off the runtime request path, since Astro is a build-time tool here, not a server; keeps the R5-critical hot path free of framework code (technical goal 2); one deployable honors Bet 2; the `POST /api/links` endpoint content-negotiates an HTML result page so R1 works with JavaScript disabled.
- **Negative**: there is no server-side rendering for the UI, so anything richer than the single form would need reworking; a hand-rolled router and static-file serving must be maintained instead of leaning on framework conveniences; the dev workflow needs the Astro dev server to proxy `/api` and `/{code}` to the real Bun server so the UI iterates with hot reload while the request path stays real.
