---
name: workstreams-execute
description: "Implement one approved workstream phase, verify it incrementally and record decisions for later phases. Use when the user requests the build."
---

# Build one phase

Read the approved phase, related decisions, project instructions, current diff and prerequisite results. Identify the exact acceptance checks. If scope is unsettled, present the missing decision before editing.

1. State the bounded change and how you will verify it, then wait for the user's go before editing, unless they have already approved this plan. Use the project's own tools. Preserve unrelated work and respect existing authorization for writes and external actions.
2. For a bug, reproduce it first and capture a failing check where possible. Make the smallest coherent change and run the narrowest relevant check. Record the result as you go.
3. If reality contradicts the spec, pause affected work. Report the mismatch, options and impact. Keep proposed scope changes separate from accepted decisions.
4. Run broader relevant checks and inspect the final diff. Map each criterion to evidence or a remaining gap. Include exact rerun instructions and distinguish pre-existing failures.
5. Append decisions to the existing log or return a handoff in chat. Give each decision an ID, rationale, evidence, status and affected pending phases. Flag stale instructions immediately and correct them if authorized.

End with changed artifacts, checks, unresolved risks and the next verification step. Keep later phases and release actions outside this run.

**Records:** use the project's own. If it has none, keep each workstream in `workstreams/<slug>/`: `README.md` (outcome and phases), `phase-<n>-<slug>.md`, `DECISIONS.md` and `TEST-RUNS.md`, the last two appended to, never rewritten. A decision entry has an ID, the decision, why, the phases it affects and any earlier decision it supersedes; it stays live until a later entry supersedes it. Research notes go in `thoughts/<slug>.md`, intake findings in `intake/<date>-<slug>.md`.
