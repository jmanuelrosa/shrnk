# ADR-0002: Persistence: embedded SQLite over Postgres or a pluggable layer

<!-- Immutable once accepted. The only permitted later edit is flipping Status to superseded-by-NNNN. -->

- **Status**: proposed
- **Initiative**: url-shortening
- **Date**: 2026-07-09

## Context

The repo is greenfield with no data layer to conform to.
R5 permits only aggregate, non-identifying usage data (`02-prd.md:60`), and technical goal 2 wants the persistence surface small and dependency-free so it can be read in one sitting.
Bet 2 and the research wedge are the easy-to-run, single-instance story (`docs/strategy/strategy.md:29`, `01-research/summary.md:35`), and KR1.1 targets roughly 1000 links (`02-prd.md:27`), a trivial write volume.
The real trade-off: PostgreSQL, or a pluggable SQLite-plus-Postgres layer (what Shlink and Kutt offer), gives operators backend choice but requires a second container and roughly doubles the storage test and abuse surface for zero benefit at this scale.

## Decision

We will persist to a single embedded SQLite database via the built-in `bun:sqlite` driver, using one `links` table in WAL mode with numbered SQL migrations applied at boot, and we will not offer Postgres or a pluggable storage backend; the owner (@jmanuelrosa) confirmed this at the stack interview.

## Consequences

- **Positive**: the persistence layer adds zero dependencies because the driver is built into the chosen runtime, so the entire storage surface is auditable; one file (`shrnk.db`) supports the one-artifact, one-process goal (technical goal 3) and simple snapshot-based backup and rollback (`sqlite3 .backup`); single-writer SQLite is a non-issue at this write volume; the only redirect-path write is a single atomic `UPDATE links SET hit_count = hit_count + 1`, satisfying R5's aggregate-only rule.
- **Negative**: no horizontal scaling, read replicas, or multi-node coordination (technical non-goals); operators cannot bring their own database engine; DB backups are sensitive because they contain creator-submitted target URLs (Security), even though they hold no clicker data.
