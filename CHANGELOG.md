# Changelog

## 4.0.0 - 2026-12-28

- Stop at verified local commits. Remote actions require explicit scope;
  a PR request stops at the PR. Observe rollouts only when asked.
- Consolidate the workflow into six Markdown skills. Fold the six-perspective
  review into Design, add personal design and model preferences, and choose
  Lite, Balanced or Full tests by risk to user journeys.
- Prefer final responses that explain assumptions, decisions, delivered changes
  and verification gaps.
- Replace the runtime and installer with editable instructions and native Git.
  See [installation and upgrades](README.md#install-gauntlet).

## 3.0.0 - 2026-07-27

- Reset Gauntlet around a compact, proportional workflow and removed controllers,
  queues, context machinery, specialist handoffs, release simulations,
  unsupported compatibility paths, and obsolete infrastructure.
- Added `orchestrate` while keeping requirements, approvals, and integration in
  the main Codex task.
- Kept exact-candidate verification, consistent pull-request landing, declared
  deployment follow-through, the six-lens Design review, and refactor safety.
