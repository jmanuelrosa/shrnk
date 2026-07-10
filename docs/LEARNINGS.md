# Learnings

Appended by /7-push-to-board after each initiative.

## 2026-07-10 - URL shortening

First initiative to complete the full pipeline (Gate 0 through board export). Exported 4 epics + 10 stories as 14 issues into Project #4, linked as native sub-issues.

**What tripped up the run**

- The board export stalled across three invocations because the `gh` token lacked the `project` scope, and the fix (`gh auth refresh -s project`) needs an interactive browser OAuth flow that cannot run inside the sandboxed session. Preflight caught it correctly, but the requirement surfaced only at stage 7. Before the next initiative, check for the `project` scope early (at `/setup-strategy` or Gate 3) so the human grants it well before the export stage.
- STATUS.md lagged GitHub: Gate 3 (PR #6) was merged but its row still read `gate-open`, needing manual reconciliation before stage 7 would run. This is the documented by-design lag, but it is a recurring first-touch cost every time a stage starts after an out-of-session merge.

**Template / convention friction**

- Branch-name mismatch: `conventions.md` says all initiative work lives on `docs/{slug}`, but this repo's config (project CLAUDE.md and STATUS.md) uses `initiative/{slug}`, and every gate PR was headed from `initiative/url-shortening`. The stage 7 preflight text ("On branch `docs/{slug}`") disagreed with reality. Reconcile the branch convention in `conventions.md` with the per-repo config, or have stages read the branch name from STATUS.md instead of hardcoding the prefix.
- Epic files have no `Board issue` field (only the story template does), so the epic URL write-back had to improvise a placement (a `**Board issue:**` line inserted under the H1). Add a `Board issue` field to the epic format in `/5-decompose` so the write-back target is explicit and consistent with stories.

**What to change before the next initiative**

1. Verify `gh auth` carries the `project` scope at strategy setup, not at stage 7.
2. Align the branch-naming convention (`docs/{slug}` vs `initiative/{slug}`) across conventions.md and the project config.
3. Give epic files a `Board issue` field mirroring the story template.
