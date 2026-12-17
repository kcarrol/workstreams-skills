---
name: workstreams-create
description: "Turn an agreed outcome into a new workstream, track or phase spec with testable acceptance criteria. Use when deciding where new work belongs."
---

# Find a home and write the spec

Read local conventions, related work, decisions and the current implementation. Identify who has the problem, what should change for them and how they will know.

## Route first

If an existing phase already covers the outcome, link it and identify any missing detail for revision. If another step serves the same goal, add a phase to that track. A track groups related phases with a common outcome. Start a separate workstream only for an independent goal. Explain the choice.

## Agree on the shape

Draft a plain-language overview with the outcome, evidence, exclusions, constraints, dependencies and ordered phases. Describe the experience after each phase. Surface costly tradeoffs and get agreement on unresolved scope before expanding it.

## Specify one verifiable result at a time

Use the project's existing format. Otherwise give each phase a stable ID and record its starting state, prerequisites, affected areas, proposed changes, risks, acceptance checks and verification method. Include a failure case. Link each criterion to its source or label it proposed.

Prefer “With zero matches, the export button explains why it is disabled” over “Improve export UX.” Check that each dependency is available before its consumer and each criterion can be observed independently. Flag assumptions that block execution. Return the spec for review without starting implementation.

**Records:** use the project's own. If it has none, keep each workstream in `workstreams/<slug>/`: `README.md` (outcome and phases), `phase-<n>-<slug>.md`, `DECISIONS.md` and `TEST-RUNS.md`, the last two appended to, never rewritten. A decision entry has an ID, the decision, why, the phases it affects and any earlier decision it supersedes; it stays live until a later entry supersedes it. Research notes go in `thoughts/<slug>.md`, intake findings in `intake/<date>-<slug>.md`.
