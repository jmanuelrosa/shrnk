## Product Team

This repo runs the Product Team pipeline (run `/product-lead` for the guide and current status). `docs/initiatives/{slug}/STATUS.md` is the state machine: stage skills refuse to run unless the predecessor gate is `approved` there. Each initiative lives on branch `initiative/{slug}`; every gate is a PR reviewed by the owners below.

### Config

| Key | Value |
|---|---|
| github_repo | jmanuelrosa/shrnk |
| project_number | 4 |
| epic_convention | parent issues with native sub-issues |
| labels | `initiative:{slug}`, `epic:{n}`, `type:story` |
| gate_owners | Gates 0/1/3 (PM): @jmanuelrosa - Gate 2 (tech lead): @jmanuelrosa - Strategy: @jmanuelrosa |
| extra_codebase_paths | none |

### Boundaries

- Never merge gate PRs or push to main; humans decide gates.
- Never edit an accepted ADR; supersede it with a new one.
- Never invent metrics, baselines, market numbers, or citations; unknowns become owned Open Questions.
- Never delete an initiative folder; killed initiatives keep their folder and kill reason in STATUS.md.
