---
name: workstreams-thought-review
description: "Help a person respond to a research note at its current stage. Use for reviewer feedback, separate from spec readiness or implementation review."
---

# Collect a reviewer's judgment

Read the current note, its sources and prior responses. Identify what is open now. At the question stage check the framing, during research check evidence gaps, and at synthesis check whether the conclusion follows.

- Give the reviewer a brief account of the claim and the strongest uncertainty. Cite any demonstrable factual mismatch separately from opinions.
- Identify where the reviewer's experience could change the conclusion. If their view is missing, ask one focused question and wait. Avoid putting a preferred answer in their mouth.
- Map supplied feedback to the exact claim. Preserve qualifications, dissent and any direct quotes accurately. Distinguish firsthand observations from hypotheses and from your own checks.
- Draft a short response with the claim, the reviewer's point, supporting evidence and what remains open. If nothing new was offered, say so and stop.

Leave the original note intact. Show the reviewer the draft before any authorized posting. Do not infer endorsement from silence.

**Records:** use the project's own. If it has none, keep each workstream in `workstreams/<slug>/`: `README.md` (outcome and phases), `phase-<n>-<slug>.md`, `DECISIONS.md` and `TEST-RUNS.md`, the last two appended to, never rewritten. A decision entry has an ID, the decision, why, the phases it affects and any earlier decision it supersedes; it stays live until a later entry supersedes it. Research notes go in `thoughts/<slug>.md`, intake findings in `intake/<date>-<slug>.md`.
