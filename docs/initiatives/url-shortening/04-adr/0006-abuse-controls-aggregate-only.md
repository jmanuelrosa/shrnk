# ADR-0006: Abuse controls: aggregate-only over per-IP, CAPTCHA, or accounts

<!-- Immutable once accepted. The only permitted later edit is flipping Status to superseded-by-NNNN. -->

- **Status**: proposed
- **Initiative**: url-shortening
- **Date**: 2026-07-09

## Context

A minimum abuse posture is the launch gate for the hosted no-auth API (R2), and R2 does not launch until the posture is verified (`02-prd.md:107`).
The red-team resolution restricts the posture to non-identifying aggregate signals with no per-creator identity (`02-prd.md:100`), and the whole wedge is provability (`01-research/summary.md:17`).
PRD Non-goal 5 forbids accounts (`02-prd.md:39`), and Bet 3 wants low friction (`docs/strategy/strategy.md:35`).
The real trade-off: per-IP rate limiting (even ephemeral RAM-only), CAPTCHA on creation, or requiring accounts for the API would each be stronger abuse controls but would fuzz the "we never process who you are into a decision" claim, add a third-party tracker, or add friction the brand rejects.

## Decision

We will use an aggregate-only abuse posture: an instance-wide in-memory token-bucket rate limit on creation (config-driven, with resolves never limited), file-based destination deny and allow lists checked at creation against downloaded feeds (never live per-URL fetches), a host-shell-only takedown CLI that flips `disabled_at` to turn a link into a 410, and a `CREATES_ENABLED=false` freeze switch; we will not use per-IP limiting, CAPTCHA, or accounts.

## Consequences

- **Positive**: keeps the "we never process who you are into a decision" claim clean for an auditor because there is no per-creator identity, preserving the provability wedge; avoids third-party-tracker CAPTCHAs (ironic for a privacy brand) and account friction; checking downloaded lists rather than live-fetching creator URLs means no SSRF surface (Security); resolves are never rate limited, honoring the R7 durability bias.
- **Negative**: a global limit lets one abuser exhaust the instance-wide creation budget and lock out legitimate creators of a hosted instance until the freeze and deny tooling reacts (Risks: global-rate-limit griefing, likelihood medium, impact medium), with the freeze switch and deny lists as the response and self-hosters unaffected; determined abusers rotate domains faster than feeds refresh, so the takedown runbook plus freeze switch is the backstop.
