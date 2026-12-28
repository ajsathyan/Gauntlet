# From a request to a local commit

[Global instructions](../router/AGENTS.md) distinguish three kinds of work:

- Research ends with an answer, not edits.
- Normal work is bounded, reversible and directly checkable.
- Material work starts with [Design](../skills/design/SKILL.md). Agree on the
  user outcome, edge cases, quality bar, authority and what must stay unchanged.
  A complete brief can be the agreement. Otherwise accept one Acceptance section.
  Present material recommendations before acting. Change plans freely, but
  surface changes to the agreement and obtain approval before continuing.

[Orchestrate](../skills/orchestrate/SKILL.md) keeps one owner for the result.
Record likely failure modes first. [Test Design](../skills/test-design/SKILL.md)
chooses Lite, Balanced or Full coverage according to what could break.

Commit each independently reviewable change locally, with its tests. Run
[Verify](../skills/verify/SKILL.md) against the integrated commit, tree and
checked base. Check the original outcome, not just implementation steps.
Report architecture separately. See [meaningful proof](meaningful-proof.md).

**Stop here by default.** Follow [GitHub discipline](github-discipline.md)
only for requested publication or rollout observation. An approved design does
not authorize a push, PR, merge or deployment.
