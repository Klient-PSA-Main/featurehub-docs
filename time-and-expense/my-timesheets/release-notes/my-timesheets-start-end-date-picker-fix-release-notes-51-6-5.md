---
title: "My Timesheets - Start/End Date Picker Fix - Release Notes - 51.6.5"
type: "Release Notes"
feature: "My Timesheets"
category: "Time & Expense"
published: "2026-09-29"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N3000000AFnNKAW"
keywords: "wrong week dates on timesheet, duplicate timesheets created, date picker corrupted next previous, timesheet week range wrong in some locales, end date before start date, 0 hour approval rows, week navigation bug, deleted timesheet, 51.6.5 timesheet fix"
---

# My Timesheets - Start/End Date Picker Fix - Release Notes - 51.6.5

> Fixes corrupted week start/end dates on My Timesheets when navigating between weeks, preventing timesheet duplication and data integrity issues.

*Release Notes · [My Timesheets](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N3000000AFnNKAW)*

---

**Release 51.6.5 — Fix**

# My Timesheets: Start/End Date Picker Fix

**Fixed:** The week date picker on My Timesheets no longer becomes corrupted when toggling between Next/Previous weeks. Previously, the picker could display a 1-day range, an end date before the start date, or a range spanning two weeks under certain locales — leading to duplicated or deleted timesheets and 0-hour approval rows. Week start and end dates are now computed consistently across all locales.

*Release 51.6.5*
