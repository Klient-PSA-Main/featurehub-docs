---
title: "My Timesheets - Timesheet Project Change Lock - Release Notes - 51.7"
type: "Release Notes"
feature: "My Timesheets"
category: "Time & Expense"
published: "2026-06-08"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N3000000ACxZKAW"
keywords: "my timesheets, timesheet, project change, timesheet project, project lookup, validation, bug fix, 51.7, timesheet details, timesheet splits, hours rollup"
---

# My Timesheets - Timesheet Project Change Lock - Release Notes - 51.7

> Release 51.7 bug fix: changing the Project on a saved Timesheet record is now blocked to prevent orphaned Timesheet Details and Splits that corrupted hour rollups on both projects.

*Release Notes · [My Timesheets](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N3000000ACxZKAW)*

---

**Release 51.7 — Fix**

# My Timesheets: Timesheet Project Change Lock

**Fixed:** Changing the *Project* field on a saved Timesheet record is no longer allowed. Previously, manually re-pointing the Project lookup left the Timesheet's child Timesheet Details and Splits on the original project, causing Logged/Billable Hours to be incorrect on both projects.

Any attempt to change the Project on an existing Timesheet now surfaces the message: *"Project cannot be changed on a saved Timesheet — its Details and Splits would remain on the original project, causing incorrect hours. Use My Timesheets to log time on a different project."*

To move time to a different project, re-enter it in My Timesheets — the supported flow creates a new Timesheet on the target project and moves the Timesheet Details under it.

*Release 51.7*
