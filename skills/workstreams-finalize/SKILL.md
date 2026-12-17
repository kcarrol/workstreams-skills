---
name: workstreams-finalize
description: "Audit a completed phase or track against acceptance checks and docs, propagate decisions to pending specs and prepare release feedback for intake."
---

# Close the loop

Compare the approved spec with delivered artifacts, decisions, test reports and user-facing instructions. Check the tested revision matches the candidate. A release recommendation never authorizes deployment.

1. Make a row for each acceptance criterion with evidence, result and gaps. Rerun relevant checks where possible. Hold readiness for missing or failing required checks. Identify the smallest repair or retest.
2. Walk the documented user path. Flag outdated instructions and missing coverage. Correct within scope and verify any corrections. Preserve what was true for earlier releases.
3. Even if release is blocked, trace each confirmed decision into every dependent pending phase. Record the target, old assumption, replacement and affected check. Apply authorized changes and verify them, otherwise provide a proposed patch. Surface orphaned work for an owner.
4. When a whole track finishes, extract reusable checks, examples or lessons with evidence and a location future work will find. Avoid elevating a one-off workaround into a rule.
5. Report ready or held, with reasons and outstanding actions. Distinguish verified, released and observed in use. If release is unconfirmed, prepare a follow-up question and where to collect evidence. After release, route actual feedback with version, source, observation and affected plan back into intake.

Leave a concise handoff a fresh session can use without the chat.
