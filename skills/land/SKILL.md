---
name: land
description: Only for requested GitHub steps. Push, open a PR or merge within the requested scope.
---

# Land

Stop at verified local commits by default. A push request stops at push. A PR request
allows the necessary push but stops at the PR. Merge only when requested. Before any
remote action, check for automatic deployments and confirm their effects are authorized.

Require independent Verify to pass for Build and applicable Architecture. Use native
`git` and `gh`. Resolve the writable head and PR base separately. Fetch before pushing;
confirm the candidate commit, tree and checked base. Stop on ambiguity or drift and
reverify affected outcomes.

Push only the verified tip, fast-forward only by default. Preserve divergent published
work. Use the established Problem, Solution, Changelog and Testing sections, plus
Security / Risk when material.

For an authorized merge, wait only for required checks and blocking reviews. Fetch again
and recheck base, PR head and remote tip. Use a permitted strategy and merge directly
with `gh pr merge --match-head-commit <verified-sha>`. Fetch the landed revision,
confirm the PR merged and check that its tree matches the verified candidate.

For any cleanup, preserve dirty or unique work, recheck refs and worktrees, and delete
only represented tips. Require an exact expected-object lease for remote deletion.

Report the requested steps completed, commit and PR links, verified revision, and any
limits. Never imply that a merge proves deployment.
