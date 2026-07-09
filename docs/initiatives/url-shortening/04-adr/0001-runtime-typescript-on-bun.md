# ADR-0001: Runtime: TypeScript on Bun over Go or Rust

<!-- Immutable once accepted. The only permitted later edit is flipping Status to superseded-by-NNNN. -->

- **Status**: proposed
- **Initiative**: url-shortening
- **Date**: 2026-07-09

## Context

This repo is greenfield: it holds only docs and no source, lockfile, or config, so there is no existing stack to conform to and stack choices were put to the owner per this stage's rules.
Bet 2 wants a single, easy-to-run instance as the trust signal and growth engine (`docs/strategy/strategy.md:29-31`).
Technical goal 2 requires a minimal audit surface on the privacy-critical path: the R5-relevant code a skeptical self-hoster reads should be a few hundred lines with zero third-party packages in that path, and research says provability is the wedge (`01-research/summary.md:17`).
The real trade-off: Go (recommended in the stack interview for its single-static-binary fit with Bet 2) and Rust (Chhoto's choice, `01-research/summary.md:27`) offer a marginally stronger binary and audit story, while TypeScript on Bun offers higher personal velocity for a solo, part-time builder.

## Decision

We will build shrnk in TypeScript on the Bun runtime, a decision the owner (@jmanuelrosa) made at the stage-4 stack interview on 2026-07-09, weighing personal velocity in TypeScript above the marginally stronger binary and audit story of Go or Rust.

## Consequences

- **Positive**: highest personal velocity for a solo, part-time builder; `bun:sqlite` is built into the runtime so the persistence layer adds zero dependencies to audit; `Bun.serve` carries the redirect hot path and `bun build --compile` is available for a stretch single-executable artifact; the no-framework core keeps the audit surface small despite the larger runtime.
- **Negative**: Bun runtime bugs become shrnk's bugs on the R5 path (Risks: Bun-runtime maturity, likelihood medium, impact medium); the container, not a static binary, becomes the primary Bet 2 artifact; Astro carries a documented "rough edges under Bun" caution; the binary and audit story is weaker than Go or Rust. Contained by using Astro at build time only and zero frameworks at runtime, so the exposed surface is just `Bun.serve` and `bun:sqlite`; the fallback is a bounded port to Node plus better-sqlite3 if a blocking runtime defect appears.
