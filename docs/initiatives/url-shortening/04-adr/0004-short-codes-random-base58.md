# ADR-0004: Short codes: random base58 over sequential IDs or hash-based dedupe

<!-- Immutable once accepted. The only permitted later edit is flipping Status to superseded-by-NNNN. -->

- **Status**: proposed
- **Initiative**: url-shortening
- **Date**: 2026-07-09

## Context

Short codes must resist enumeration and scraping for a privacy brand, must not leak creation volume, and must not entangle unrelated creators' links.
KR1.1 targets roughly 1000 links (`02-prd.md:27`).
The real trade-off: sequential auto-increment IDs encoded to base62 are compact but enumerable, and content-hash codes that dedupe identical URLs save rows but create information leaks; both were weighed against a sparse random scheme.

## Decision

We will generate 7-character base58 codes (no `0OIl` ambiguity) from a CSPRNG, giving a roughly 2.2e12 space, handle the rare collision as a bounded retry on the primary-key insert, and deliberately not dedupe, so the same URL submitted twice yields different codes.

## Consequences

- **Positive**: the space is sparse enough that enumeration and scraping are impractical at KR1.1 scale, and uniform, unthrottled 404s make walking it yield only noise (Security: enumeration/scraping); non-sequential codes leak no creation volume; no dedupe means nobody can probe whether a given URL has already been shortened, and unrelated creators are never linked to one code, so one creator's abuse report never kills another creator's link.
- **Negative**: codes are not human-friendly or guessable; a CSPRNG plus a collision-retry path must be maintained on the create path; identical URLs are stored as separate rows rather than collapsed, which is accepted as trivial at this scale.
