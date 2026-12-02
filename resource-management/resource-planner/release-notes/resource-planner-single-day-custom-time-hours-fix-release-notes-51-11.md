---
title: "Resource Planner - Single-Day Custom Time Hours Fix - Release Notes - 51.11"
type: "Release Notes"
feature: "Resource Planner"
category: "Resource Management"
published: "2026-09-08"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0As000000FjMbKAK"
keywords: "resource planner, resource planning, resource allocation, capacity planning, utilization tracking, project staffing, PAS, TAS, time-based scheduling, distribute evenly, swap resource, compare resources, color coding, single-day schedule, start time, end time, scheduled hours"
---

# Resource Planner - Single-Day Custom Time Hours Fix - Release Notes - 51.11

*Release Notes · [Resource Planner](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0As000000FjMbKAK)*

---

Release 51.11 — Fix

# Resource Planner: Single-Day Custom Start/End Time Hours Fix

**Fixed:** When creating a single-day schedule from the Resource Plan, the custom Start and End Times are now used to calculate scheduled hours if Total Hours is left blank — so entering 9:00 AM to 1:00 PM books 4 hours instead of defaulting to a full effort-based day.

#### 🚨 Upgrade Considerations 🚨

- **Behavior change:** The same input now produces different scheduled hours. A single-day schedule with Start Time 9:00 AM, End Time 1:00 PM and 100% effort previously booked a full work-schedule day (for example 8 hours); it now books 4 hours.
- **When it applies:** Only when Start Date equals End Date, both Start Time and End Time are set, and Total Hours is left blank. Multi-day schedules, and any schedule where Total Hours is entered explicitly, are unchanged.
- **Existing schedules are not recalculated.** The new calculation runs when a schedule is created or saved, so schedules booked before the upgrade keep their current hours.
- **Action:** If your team has been entering Start/End Times as informational notes while relying on effort-based hours, tell planners that those times now drive the hours — or leave the time fields blank to keep the effort-based result.

*Release 51.11 — August 20, 2026*
