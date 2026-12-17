---
name: workstreams-review
description: "Assess whether a workstream plan or phase is ready to execute. Use for spec gaps, dependencies and drift from actual project state."
---

# Check readiness

Identify the requested scope and read its parent goal, dependencies, relevant decisions and actual project files. If given a change request, trace it to the requirement it serves. Make missing access visible.

Review in dependency order. Adapt the check to the state of each unit.

- **Outline** — Can a reader identify the intended user, outcome, exclusions, owner and sequence? Flag decisions needed to write a spec.
- **Detailed spec** — Trace each requirement to a phase and an observable check. Verify named interfaces, paths and prerequisites exist or have a producing phase. Look for failure handling and conflicts with existing behavior.
- **In progress** — Compare the diff and recorded results with the approved scope. Check whether a decision already made invalidates a later step. Preserve completed history.

For each finding give severity, location, evidence, consequence and the smallest question or correction that would resolve it. Distinguish verified blockers from suspected risks. Explain what you could not check.

Return a verdict per unit (ready, blocked or needs evidence) and identify the first executable phase. A clean review grants no permission to build. Leave the spec unchanged.

**Records:** use the project's own. If it has none, keep each workstream in `workstreams/<slug>/`: `README.md` (outcome and phases), `phase-<n>-<slug>.md`, `DECISIONS.md` and `TEST-RUNS.md`, the last two appended to, never rewritten. A decision entry has an ID, the decision, why, the phases it affects and any earlier decision it supersedes; it stays live until a later entry supersedes it. Research notes go in `thoughts/<slug>.md`, intake findings in `intake/<date>-<slug>.md`.
