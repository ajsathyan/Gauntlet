---
name: orchestrate
description: Keep implementation integrated and delegate independent work when useful. Use for every implementation in Gauntlet.
---

# Orchestrate

Keep connected work with one owner. The main agent stays available to the user
and owns intent, scope, approvals, integration, and the final answer. Respect
user limits on delegation. Create user-visible tasks only on explicit request.

When delegation helps, give each subagent a distinct outcome or question and
non-overlapping edit ownership. Have it report directly to the main agent.

Brief for judgment, not just execution. Explain the user's goal, how the work
fits into the whole, what must stay unchanged, and how to observe success.
Share relevant preferences, decisions and their rationale, and concrete
references where useful. Leave implementation choices open within those
bounds. Skip unrelated history.

Honor explicit user model and effort choices. By default, use the latest Sol for
every subagent, including bulk reading and routine pattern implementation.
Resolve the newest Sol from the spawnable model list on first use each session
and refresh if availability changes. If the model is unavailable, report it
and keep work local where possible. Never silently switch families.

Pass the model and `reasoning_effort` explicitly with `fork_turns: "none"`.
Default to `medium`. Use `high` for substantial ambiguity, difficult reasoning,
or complex dependencies. Use higher effort only at the user's explicit request.

Use deterministic tools for mechanical extraction. Split oversized inputs and
report omissions, truncation, and unreadable sources. Assignment boundaries
aren't security controls.

Pass credible failure modes with implementation or test review. Require
`test-design` for tests planned, written, changed, reviewed, or audited.
The main agent checks integrated test choices against the same gate.

Collect concise findings with references, changes, check results, and open issues.
Check the assembled result against the user's intent, especially where parts
interact. Inspect the evidence and preserve independent verification against
accepted outcomes and the exact committed candidate. Worker summaries alone
aren't proof.
