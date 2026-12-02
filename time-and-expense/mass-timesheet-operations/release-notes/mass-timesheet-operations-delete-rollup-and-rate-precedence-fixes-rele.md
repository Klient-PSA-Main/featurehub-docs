---
title: "Mass Timesheet Operations - Delete Rollup & Rate Precedence Fixes - Release Notes - 51.9.5"
type: "Release Notes"
feature: "Mass Timesheet Operations"
category: "Time & Expense"
published: "2026-07-06"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AbntKAC"
keywords: "mass timesheet operations, delete rollup, actual hours, resource utilization, disable milestone, move task, bill rate precedence, cross-project move"
---

# Mass Timesheet Operations - Delete Rollup & Rate Precedence Fixes - Release Notes - 51.9.5

> Deleting entries now recomputes project/assignment actuals and resource utilization; the move task list respects the Disable Milestone setting; and cross-project bill rate follows the standard precedence.

*Release Notes · [Mass Timesheet Operations](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AbntKAC)*

---

Release 51.9.5 — Fix

# Mass Timesheet Operations: Actuals & Utilization Update on Delete

**Fixed:** Corrections to how Mass Timesheet Operations keeps totals accurate after deletes and moves, plus task-list consistency with My Timesheets.

- Deleting timesheet entries now recomputes the affected project/assignment **actual hours** and **resource utilization**, so totals no longer stay stale after a delete.
- The move-destination task list now respects your org's **Disable Milestone** setting — milestone tasks are hidden when that setting is on (matching My Timesheets).
- On a cross-project move, the bill rate now follows the standard precedence — a rate you typed, then the destination task rate, then the date-effective assignment rate, then the project assignment's rate — matching My Timesheets.

*Release 51.9.5*
