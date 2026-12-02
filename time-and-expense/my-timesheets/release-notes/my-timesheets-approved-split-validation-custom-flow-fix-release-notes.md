---
title: "My Timesheets - Approved Split Validation Custom Flow Fix - Release Notes - 51.9"
type: "Release Notes"
feature: "My Timesheets"
category: "Time & Expense"
published: "2026-07-02"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0As000000E04JKAS"
keywords: "my timesheets, timesheet, timesheet details, timesheet splits, approved splits, validation, daily rates, custom flow, rate update, bug fix, 51.9, validateLockedSplits"
---

# My Timesheets - Approved Split Validation Custom Flow Fix - Release Notes - 51.9

> Release 51.9 bug fix: the validation that blocks edits to Timesheet Details with approved Timesheet Splits no longer errors on legitimate Daily Rate updates made by custom flows.

*Release Notes · [My Timesheets](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0As000000E04JKAS)*

---

Release 51.9 — Fix

# My Timesheets: Approved Timesheet Split Validation Fix for Custom Flows

**Fixed:** Custom flows that update Daily Rates on Timesheet Details with approved Timesheet Splits no longer fail with a validation error.

To protect data integrity, a prior release added a server-side validation that prevents Timesheet Details from being modified when their related Timesheet Splits are approved (otherwise the change would not propagate to the approved child Splits, causing mismatched hours and rates between parent and child records). That validation was also firing for legitimate automated rate updates — for example, a custom flow that recalculates and writes Daily Rates onto both the approved Splits and their Timesheet Details. This fix allows those custom-flow rate updates to complete while still blocking unintended manual edits to records with approved Splits.

*Release 51.9 — July 17, 2026*
