---
name: workstreams-finalize
description: "Audit a completed phase or track against acceptance checks and docs, propagate decisions to pending specs and prepare release feedback for intake."
---

# Close the loop

Compare the approved spec with delivered artifacts, decisions, test reports and user-facing instructions. Check that the version tested is the version you'd ship. A release recommendation never authorizes deployment.

1. Make a row for each acceptance criterion with evidence, result and gaps. Rerun relevant checks where possible. Hold readiness for missing or failing required checks. Identify the smallest repair or retest.
2. Walk the documented user path. Flag outdated instructions and missing coverage. Correct within scope and verify any corrections. Preserve what was true for earlier releases.
3. Even if release is blocked, trace each confirmed decision into every dependent pending phase. For each, record the file, what it still assumes, what replaces it and which check changes. Apply authorized changes and verify them, otherwise provide a proposed patch. Surface orphaned work for an owner.
4. When a whole track finishes, extract reusable checks, examples or lessons with evidence and a location future work will find. Avoid elevating a one-off workaround into a rule.
5. Report ready or held, with reasons and outstanding actions. Say which is true: verified (the checks pass), released (it shipped) or observed in use (someone has used it). If release is unconfirmed, prepare a follow-up question and where to collect evidence. After release, route actual feedback with version, source, observation and affected plan back into intake.

Leave a concise handoff a fresh session can use without the chat.

**Records:** use the project's own. If it has none, keep each workstream in `workstreams/<slug>/`: `README.md` (outcome and phases), `phase-<n>-<slug>.md`, `DECISIONS.md` and `TEST-RUNS.md`, the last two appended to, never rewritten. A decision entry has an ID, the decision, why, the phases it affects and any earlier decision it supersedes; it stays live until a later entry supersedes it. Research notes go in `thoughts/<slug>.md`, intake findings in `intake/<date>-<slug>.md`.
