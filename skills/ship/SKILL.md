---
name: ship
description: Only when asked to observe a rollout. Report deployment and production evidence separately.
---

# Ship

Observe the requested rollout and its existing monitoring. Keep merged, deployed and
verified in production separate. Don’t infer success from a green build. Missing
production evidence means “Cannot verify.” Don’t dispatch or rerun deployment workflows,
manufacture monitoring or roll back on your own.

Identify the deployed revision and its evidence. If no deployment is declared, report
“Not configured.” Preserve unrelated work and report any unresolved risk.
