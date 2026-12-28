---
name: verify
description: Independently check agreed outcomes against the exact committed change before reporting success or publishing.
---

# Verify

Independently compare the finished change with the agreed requirements, not the
implementation plan. Bind the result to the exact commit, tree and checked base. Check
required non-effects. A known failure fails; missing required evidence blocks a pass.
Continue other available checks. Report architecture separately.

Confirm the repository, commit, tree and checked base with native Git. For each
outcome, show the observable result, evidence and a plausible wrong case. Apply
`test-design` to tests offered as proof. A green command or worker report alone isn’t
proof. Note who verified and any limits on independence.

Report Build as Failed for any known failure, Blocked for missing required proof
otherwise, or Passed. Report Architecture separately as Passed, Failed, Blocked or Not
applicable. Do not publish unless Build and applicable Architecture pass on the same
revision.

Prefer a concise final response: assumptions that mattered, decisions and reasons,
delivered changes, checks and unresolved gaps. Include commit IDs and distinguish local
results from external effects.
