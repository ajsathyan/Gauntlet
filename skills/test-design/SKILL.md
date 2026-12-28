---
name: test-design
description: Use when planning, writing, changing, reviewing or auditing tests, or when proof is unclear.
---

# Test Design

Before implementation, identify credible failure modes and how to observe them. Start
with what could break for a user. Try to break the affected critical journeys and their
edge cases. Check the actual outcome, including persisted state and recovery when
relevant.

No hard-coding to pass tests. Don’t special-case fixtures, users, paths or environments.
Don’t copy implementation values into assertions or derive expected results from the
code under test. Use independent expectations and vary inputs so a canned answer fails.

Organize tests into three nested suites using shared cases and existing project tooling.
Don’t duplicate tests or introduce a runner just for these labels. Choose by the risk of
the change being tested or released, not the size of the diff. Always include required
project checks.

| Suite | Use for | Coverage |
|---|---|---|
| Lite | Isolated, low-risk change | Affected path and its most likely failure. For static edits, use relevant content or layout checks. |
| Balanced | Feature or change spanning a user journey | Lite plus connected flows, boundaries, errors and recovery. |
| Full | Shared infrastructure, billing, authentication, migrations or broad releases | Balanced plus all critical product journeys, relevant edge cases and the complete safe regression suite. |

Keep tests that catch distinct failures. Before deleting one, show equivalent coverage
or explain why the behavior was retired. A low-risk edit may need no new test.

Escalate when the impact is unclear. Never downgrade to get a pass. For a bug,
demonstrate failure before the fix and success after when possible. Report the suite,
why it fits and any gaps. Don’t run destructive, paid or live actions without authority.
