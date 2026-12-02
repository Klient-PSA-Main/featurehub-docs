---
title: "My Timesheets - Re-submit Rejected Times with Hide Weekends Fix - Release Notes - 51.11"
type: "Release Notes"
feature: "My Timesheets"
category: "Time & Expense"
published: "2026-09-08"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0As000000FjMeKAK"
keywords: "my timesheets, re-submit rejected times, hide weekends, rejected timesheet, timesheet splits, timesheet approval, missing hours, Klient PSA"
---

# My Timesheets - Re-submit Rejected Times with Hide Weekends Fix - Release Notes - 51.11

> Re-submitting a rejected time entry with Hide Weekends active now saves the hours you entered instead of deleting the entry or using an adjacent day.

*Release Notes · [My Timesheets](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0As000000FjMeKAK)*

---

Release 51.11 — Fix

# My Timesheets: Re-submit Rejected Times with Hide Weekends

**Fixed:** Using **Re-submit Rejected Times** while the **Hide Weekends** view is active now re-submits the rejected entry with the hours you entered, instead of deleting the entry or saving hours taken from an adjacent day.

#### 🚨 Upgrade Considerations 🚨

- This fix prevents the problem from recurring. Entries already affected before upgrading are not repaired automatically.
- Review timesheets where resources used **Re-submit Rejected Times** with **Hide Weekends** turned on, and correct any entries showing unexpected hours.
- Entries that were removed by this defect may still be recoverable from the Salesforce Recycle Bin.

*Release 51.11 — August 20, 2026*
