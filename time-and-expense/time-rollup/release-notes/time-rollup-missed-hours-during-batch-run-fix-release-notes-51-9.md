---
title: "Time Rollup - Missed Hours During Batch Run Fix - Release Notes - 51.9"
type: "Release Notes"
feature: "Time Rollup"
category: "Time & Expense"
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ARwbKAG"
keywords: "hours not updating, project totals wrong, missing logged hours, recalculate hours on projects and tasks, rollup batch skipped hours, time not totaling, stale project totals, hours dropped during batch, task totals out of date fix"
---

# Time Rollup - Missed Hours During Batch Run Fix - Release Notes - 51.9

*Release Notes · [Time Rollup](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ARwbKAG)*

---

51.9 Release — Fix

# Time Rollup: Missed Hours During an Active Batch

**Fixed:** Logged hours saved while a time rollup batch was already running could be silently skipped, leaving project and task totals out of date until someone manually ran “Recalculate Hours on Projects and Tasks.” Rollups now detect this case and reprocess the affected hours automatically.

#### What was happening

When timesheet hours are logged, Klient flags the project for a rollup and runs the time rollup batch to total those hours onto projects and tasks. When the batch finished, it cleared the project’s “needs rollup” flag regardless of whether new hours had been saved while it was still running. Any hours saved during that window were left unaccounted for — and because the flag had already been cleared, neither the next save nor the scheduler picked them up. The result was project and task totals that looked stale until a manual recalculation was run.

### The fix

- The batch now records the time it started.
- Before clearing the project’s rollup flag, it checks whether any timesheet splits on that project were created or modified after the batch began.
- If newer hours are found, the flag stays set so the next scheduler cycle rolls them up — no hours are dropped.

**No new fields, settings, or permissions. No upgrade action required.**

*Release 51.9*
