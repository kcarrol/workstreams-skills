---
name: workstreams-iterate
description: "Revise an existing spec from review feedback, a decision or a discussion thread. Use when the plan needs to change before work continues."
---

# Reconcile feedback with the plan

Read the baseline spec, the complete available discussion, decision history and dependent phases. Note missing context. Treat a routing suggestion as a pointer to a file, never as approval for its contents.

1. List each proposed change with its source and disposition. Distinguish accepted, superseded, disputed and unanswered items. Preserve requirements nobody asked to change.
2. Resolve against recorded decisions. If two accepted requirements conflict, quote the conflicting details and ask which governs. Hold affected edits.
3. Show the smallest change set by target, old behavior, new behavior and affected checks. Identify dependencies and changes to scope separately.
4. Apply only authorized revisions to pending work. For completed work, record a follow-up that links back to the original result. Preserve the historical record.
5. Read the updated plan as a whole. Check cross-references, ordering and acceptance tests. Report applied changes, skipped suggestions with reasons and decisions still needed.

For example, if empty exports become valid, revisit the disabled-button criterion and its test together. Leave unrelated file naming rules intact.

**Records:** use the project's own. If it has none, keep each workstream in `workstreams/<slug>/`: `README.md` (outcome and phases), `phase-<n>-<slug>.md`, `DECISIONS.md` and `TEST-RUNS.md`, the last two appended to, never rewritten. A decision entry has an ID, the decision, why, the phases it affects and any earlier decision it supersedes; it stays live until a later entry supersedes it. Research notes go in `thoughts/<slug>.md`, intake findings in `intake/<date>-<slug>.md`.
