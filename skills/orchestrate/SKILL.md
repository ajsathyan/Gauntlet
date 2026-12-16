---
name: orchestrate
description: Keep implementation integrated and delegate independent work when useful. Use for every implementation in Gauntlet.
---

# Orchestrate

Keep connected work with one owner. The main agent stays available to the user
and owns intent, scope, approvals, integration, and the final answer. Respect
user limits on delegation. Create user-visible tasks only on explicit request.

When delegation helps, give each internal subagent a distinct outcome or question,
relevant sources, constraints, and non-overlapping edit ownership. Have it report
directly to the main agent for integration rather than passing work between agents.

Honor explicit user model choices. Otherwise, use the latest available Sol for
every subagent, including bulk reading and routine pattern implementation.
Resolve the newest Sol from the spawnable model list on first use each session
and refresh if availability changes. Pass the selected model explicitly with
`fork_turns: "none"` and enough context to work independently. If the model is
unavailable, report it and keep work local where possible. Never silently
switch families.

Use deterministic tools for mechanical extraction. Split oversized inputs and
report omissions, truncation, and unreadable sources. Assignment boundaries
aren't security controls.

Pass credible failure modes with implementation or test review. Require
`test-design` for tests planned, written, changed, reviewed, or audited.
The main agent checks integrated test choices against the same gate.

Collect concise findings with references, changes, check results, and open issues.
Inspect the evidence and preserve independent verification against accepted
outcomes and the exact committed candidate. Worker summaries alone aren't proof.
