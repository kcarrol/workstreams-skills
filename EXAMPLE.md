---
title: Why is my export empty?
---

# Why is my export empty?

A fictional example using the [nine skills](README.md#pick-a-starting-point). Each section shows what to save for the next session.

## Intake

A support ticket (S1) says “I clicked export and got a file with just headings.” A meeting note (M1) suggests switching from CSV to Excel. A reproduction (R1) finds that the current filter matches zero records. Clearing it restores 12 rows and the export contains all 12.

**intake-review** routes S1 and R1 to the export track. M1 is a proposed remedy. Keep it separate from the observed problem.

## Thoughts

**thought** asks whether the format or the empty filter result explains S1. R1 supports the filter explanation. A header-only file with matching rows would challenge it. Check whether anyone relies on downloading a blank template.

**thought-review** captures the product owner's reply, “Templates are available separately. Keep CSV and tell people why they can't export.” Record decision **D1** to disable export at zero rows. The evidence explains this reproduction only.

## Specs

**create** outlines P1 for export behavior and P2 for onboarding. P1 has two criteria. With zero matches the export action is disabled (C1) and the reason is visible (C2). Keep file format unchanged.

**iterate** folds in a keyboard user's feedback. C2 now requires the reason to be readable without hovering.

**review** checks the existing plan. P1 can proceed. P2 still asks new users to download a zero-row CSV. Flag P2 as blocked by D1 until its walkthrough changes.

## Creation

**execute** adds a disabled state and an inline explanation in build A. The handoff links C1 and C2 to D1. A later tooltip edit produces candidate B.

**test** preserves the run history.

| Build | C1 | C2 | Evidence |
| --- | --- | --- | --- |
| A | Pass | Pass | Zero matches, no download, inline reason visible with keyboard alone |
| B | Unrun | Unrun | Tooltip changed after the last run |

**finalize** holds B. Repeat both checks on B and verify export still works with matching rows. Correct the help page's “always works” claim. Replace P2's empty download step with “Clear the filter, confirm 12 rows, export and count 12 data rows.” Keep the test for the zero state too.

## Next intake

Suppose B passes the retest and ships. A new ticket (S2) says “I see why export is disabled, but how do I clear the filter?” Save S2 against B. Route it to the onboarding track and check whether users can find the reset control. D1 still stands.
