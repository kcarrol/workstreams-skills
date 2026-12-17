# Decisions: export

## D1: Disable export at zero rows (2026-12-15)

- **Decision:** with zero matches, disable export and show the reason. Keep CSV.
- **Why:** templates are available separately, and a file with headings only confuses people (S1, R1; the product owner's review of the [thought](../../thoughts/empty-export.md)).
- **Evidence:** explains R1 only.
- **Status:** live
- **Affects:** P1 (C1, C2)
