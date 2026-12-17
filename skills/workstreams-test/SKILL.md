---
name: workstreams-test
description: "Walk a workstream testing plan against a specific build or artifact and record observed results. Use for QA, retests or missing verification plans."
---

# Run the testing plan

Identify the version under test, environment, acceptance criteria and last run. Compare the current plan and build with the previous run to select affected checks. If a plan is missing, draft one from the criteria before running. Never invent expected behavior to fit the result.

For each check, record the starting conditions, action, expected result and evidence needed. Include the primary path, a boundary and a failure case where relevant. Use safe fixtures. Hold steps that need unavailable access, destructive actions or unapproved live changes.

Run the available checks. For a visual claim inspect the rendered result. For a human judgment collect the tester's words. Source inspection alone cannot establish either. A workaround never passes a failing primary path.

Append a dated run report with version, environment and a row per check. Include ID, expected, actual, evidence and status (pass, fail, blocked or unrun). Preserve earlier attempts. For failures give minimal reproduction steps and impact. Claim a regression only with a verified earlier success under comparable conditions.

Report gaps and the next retest. Keep issue filing separate from the report.

**Records:** use the project's own. If it has none, keep each workstream in `workstreams/<slug>/`: `README.md` (outcome and phases), `phase-<n>-<slug>.md`, `DECISIONS.md` and `TEST-RUNS.md`, the last two appended to, never rewritten. A decision entry has an ID, the decision, why, the phases it affects and any earlier decision it supersedes; it stays live until a later entry supersedes it. Research notes go in `thoughts/<slug>.md`, intake findings in `intake/<date>-<slug>.md`.
