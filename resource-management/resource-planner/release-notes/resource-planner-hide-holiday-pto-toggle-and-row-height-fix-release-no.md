---
title: "Resource Planner - Hide Holiday PTO Toggle and Row Height Fix - Release Notes - 51.7"
type: "Release Notes"
feature: "Resource Planner"
category: "Resource Management"
published: "2026-06-08"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N3000000AFc5KAG"
keywords: "hide holiday pto toggle not working, pto still counted in totals, holiday hours in scheduled total, time off not excluded, white line between planner cells, hide pto no effect, exclude vacation hours planner, row height gap resource planner"
---

# Resource Planner - Hide Holiday PTO Toggle and Row Height Fix - Release Notes - 51.7

*Release Notes · [Resource Planner](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N3000000AFc5KAG)*

---

51.7 Release — Fix

# Resource Planner: Hide Holiday/PTO Toggle and Row Height Fix

**Fixed:** Two related issues on the Resource Planner — the **Hide Holiday/PTO** toggle now actually hides PTO and Holiday hours from resource totals, and the visual "white line" between scheduled cells caused by inconsistent row heights is gone.

#### What was happening

1. **Hide Holiday/PTO toggle had no effect on the Project Resource Plan.** When the planner was grouped by Project in the Planned, Utilization, or Availability views, turning the toggle ON did not actually exclude PTO or Holiday hours — they were still being folded into each resource's Scheduled Hour totals (and emitted as schedule events). The toggle visually flipped but the numbers stayed the same.
2. **Thin white lines / inconsistent row heights** showed up between scheduled cells on the planner, because the time/schedule cell containers had no enforced height.

### The fix

- **Toggle now respected.** `PlannerService` skips folding time-off and holiday hours into the combined-off-hours map (and the resulting schedule events) when the Hide Holiday/PTO toggle is ON. Toggle OFF behavior is unchanged.
- **Row height pinned.** The Resource Planner time/schedule cells now have a fixed `46px` height, eliminating the gap that produced the "white line" effect.

**No new fields, settings, or permissions. No upgrade action required.**

*Release 51.7*
