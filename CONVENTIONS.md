---
title: Where the records live
---

# Where the records live

The skills compound through what they leave behind. A decision made while building has to reach the specs that haven't run yet, and a test run has to be there for the next retest. That only works if every skill knows where to look.

If your project already keeps specs, decisions and test results somewhere, the skills use that. If it doesn't, they use this layout. Each skill carries a one-line copy of it, so they still work when you copy only the skill folders.

```text
thoughts/<slug>.md                  a research note (thought, thought-review)
intake/<date>-<slug>.md             findings from one source (intake-review)
workstreams/<slug>/
  README.md                         the outcome, what's out of scope, and the phases with their status
  phase-<n>-<slug>.md               one phase: starting state, changes, criteria (C1, C2…) and how to check them
  DECISIONS.md                      every decision, appended, never rewritten
  TEST-RUNS.md                      every test run, appended, never rewritten
```

## A decision

One entry per decision in `DECISIONS.md`, newest at the bottom:

```markdown
## D1: Disable export at zero rows (2026-12-15)

- **Why:** templates are available separately; an empty file confuses people (S1, R1).
- **Affects:** P1 (C1, C2)
```

A later decision that replaces it is a new entry, not an edit:

```markdown
## D4: Allow an empty export with a warning (2027-01-20)

- **Supersedes:** D1
- **Why:** …
- **Affects:** P1 (C1, C2)
```

Nothing above the newest entry is ever changed. A decision is live until a later entry supersedes it, so to see whether D1 still stands, read down the file. That history is what lets `finalize` and `review` find a pending phase that still assumes the old answer.

## A test run

One section per run in `TEST-RUNS.md`, newest at the bottom, with the build, the environment and a row per check:

```markdown
## 2026-12-16: build A, staging

| Check | Expected | Actual | Status |
| --- | --- | --- | --- |
| C1 | Zero matches: export disabled, no download | Disabled, no download | pass |
```

The [example](example/) is a workstream kept this way.
