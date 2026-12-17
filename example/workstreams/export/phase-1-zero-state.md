# P1: disable export at zero rows

**Status:** in progress. Build A passed C1 and C2. Candidate B changes the tooltip and hasn't been tested.
**Starting state:** with zero matches, export downloads a CSV with headings only (R1).
**Follows:** D1.

## Changes

- With zero matches, the export button is disabled.
- A reason sits beside it, inline: "No records match your filter. Clear it to export."
- The file format doesn't change.

## Criteria

| ID | Criterion | How to check |
| --- | --- | --- |
| C1 | With zero matches, export is disabled and nothing downloads | Set a filter that matches nothing; try to export |
| C2 | The reason is readable without hovering (changed after a keyboard user's feedback) | Same filter; reach the button by keyboard alone and read the reason |

Failure case: with matching records, export must still download every row.
