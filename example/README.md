# Example: why is my export empty?

The [worked example](../EXAMPLE.md) as files, kept the [usual way](../CONVENTIONS.md). It stops just before `finalize`: build A passed both checks, candidate B changed the tooltip and hasn't been tested, and phase 2 still assumes an empty export.

Point your agent at this folder and try:

- "Use workstreams-review on `example/workstreams/export`. Which phase can we start?"
- "Use workstreams-finalize on phase 1 of `example/workstreams/export`. Can we ship B?"

Then compare what it finds with the Specs and Creation sections of the [worked example](../EXAMPLE.md).

| File | What it is |
| --- | --- |
| [intake/2026-12-14-export-ticket.md](intake/2026-12-14-export-ticket.md) | The ticket, the meeting note and the reproduction, routed |
| [thoughts/empty-export.md](thoughts/empty-export.md) | Filter or format? The note and the product owner's reply |
| [workstreams/export/README.md](workstreams/export/README.md) | The outcome and its two phases |
| [workstreams/export/phase-1-zero-state.md](workstreams/export/phase-1-zero-state.md) | Disable export at zero rows, and say why |
| [workstreams/export/phase-2-onboarding.md](workstreams/export/phase-2-onboarding.md) | The onboarding walkthrough, not yet updated for D1 |
| [workstreams/export/DECISIONS.md](workstreams/export/DECISIONS.md) | D1 |
| [workstreams/export/TEST-RUNS.md](workstreams/export/TEST-RUNS.md) | Build A's run |
| [docs/export.md](docs/export.md) | The help page, which still says export always works |
