---
name: workstreams-thought
description: "Develop an evidence-backed research note from a question or rough idea before deciding what to build. Use to explore alternatives or revisit a hypothesis."
---

# Develop a thought

A note moves through three stages: **question** (step 1), **research** (steps 2 and 3) and **synthesis** (step 4). Record the current stage at the top of the note, and offer it for review at the end of each stage before going on.

Start from the question the user needs to decide. Find related notes and prior decisions by topic, including rejected approaches. Cite only records you actually found. If revisiting a note, preserve the original thesis and show what changed.

1. State a tentative answer and an observation that would overturn it. Identify what the available sources can and cannot settle.
2. Investigate the strongest competing explanation. Trace claims to primary evidence with precise locations. Check whether apparently independent accounts repeat the same source. Keep private details out of external queries.
3. Compare explanations against the same criteria. Mark observations, inferences and unresolved claims separately. If the evidence runs out, design the smallest check that would distinguish the alternatives.
4. Draft a note in the project's format or return it in chat. Include the question, current thesis, evidence for and against, links to prior work, remaining uncertainty and implications if true.

End with one decision for the reviewer. For example, if exports look empty, ask whether the team can reproduce the problem with a known matching record before proposing a new export format. Keep conclusions provisional until reviewed.

**Records:** use the project's own. If it has none, keep each workstream in `workstreams/<slug>/`: `README.md` (outcome and phases), `phase-<n>-<slug>.md`, `DECISIONS.md` and `TEST-RUNS.md`, the last two appended to, never rewritten. A decision entry has an ID, the decision, why, the phases it affects and any earlier decision it supersedes; it stays live until a later entry supersedes it. Research notes go in `thoughts/<slug>.md`, intake findings in `intake/<date>-<slug>.md`.
