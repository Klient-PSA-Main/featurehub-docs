---
title: "My Timesheets - Empty Timesheet Cleanup on Project Change - Release Notes - 51.11"
type: "Release Notes"
feature: "My Timesheets"
category: "Time & Expense"
published: "2026-09-08"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0As000000FjfxKAC"
keywords: "my timesheets, empty timesheet, zero hours, project change, task change, timesheet cleanup, orphan timesheet, mobile timesheet, approval request"
---

# My Timesheets - Empty Timesheet Cleanup on Project Change - Release Notes - 51.11

> Changing the project or task on a timesheet row no longer leaves an empty zero-hour weekly timesheet behind.

*Release Notes · [My Timesheets](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0As000000FjfxKAC)*

---

Release 51.11 — Fix

# My Timesheets: Empty Timesheet Cleanup on Project Change

**Fixed:** Changing the project or task on a timesheet row no longer leaves an empty, zero-hour weekly timesheet behind — when the change moves the entry to a different weekly timesheet and nothing remains on the old one, it is now deleted automatically, in both My Timesheets and the mobile timesheet.

#### 🚨 Upgrade Considerations 🚨

- A weekly timesheet is only removed when it has no remaining rows, task times, or splits, and only while its approval status is blank, Rejected, or Recalled — submitted and approved timesheets are never deleted.
- Cleanup respects delete permission on the Timesheet object. Users who can't delete timesheets keep the previous behaviour.

*Release 51.11 — August 20, 2026*
