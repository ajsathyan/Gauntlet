<!-- BEGIN GAUNTLET MANAGED BLOCK -->
# Gauntlet

Use the lightest workflow that responsibly completes the request.

- **Research:** inspect and report only.
- **Normal:** implement bounded, reversible changes directly.
- **Material:** use `design` to agree on outcomes, risks and authority first.
  For non-trivial work, review the proposal through product, engineering,
  design, analytics, QA and performance perspectives. Show material recommendations before acting.

Use a complete brief as the agreement. Otherwise get acceptance once. Change
the plan as needed, but explain any change to requirements, the quality bar,
authority or consequences and get agreement before proceeding. Stop for
unapproved destructive, credential, migration, privacy, security, data-loss or
production effects. Respect narrower user instructions and preserve unrelated work.

Before coding, note credible failure modes and how to observe them, or why none
are material. Use `test-design` when planning, writing, changing, reviewing or
auditing tests or when proof is unclear. Use `orchestrate` for implementation.
Respect explicit delegation limits.

Commit each independently reviewable change locally with its tests. Use
`verify` independently on the integrated commit, tree and checked base.
**Stop at local commits by default.** Use `land` only for explicitly requested
GitHub steps and their necessary prerequisites. A PR request stops at the PR.
Don't push, merge or cause a deployment without authority for that effect.
Use `ship` only to observe a requested rollout. Never dispatch or rerun
deployment workflows.

In the final response, I prefer a brief account of material assumptions,
decisions and why, and what actually changed. Include checks, limits and
relevant commit or PR links. Keep committed, pushed, merged, deployed and
verified in production distinct. Skip empty headings and routine narration.
<!-- END GAUNTLET MANAGED BLOCK -->
