---
title: "My Timesheet - Task Selector Scroll Fix - Release Notes - 51.7"
type: "Release Notes"
feature: "My Timesheets"
category: "Time & Expense"
published: "2026-06-08"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N3000000AFU1KAO"
keywords: "can't scroll task selector, task dropdown cut off bottom, popover off screen last row, can't select task on bottom project, have to zoom out to pick task, project task picker hidden, task list overflows viewport, cannot choose task last row"
---

# My Timesheet - Task Selector Scroll Fix - Release Notes - 51.7

*Release Notes · [My Timesheets](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N3000000AFU1KAO)*

---

51.7 Release — Fix

# My Timesheet: Task Selector Scroll Fix

**Fixed:** On long timesheets, the project/task selector popover on the last row no longer overflows the viewport. Users can now scroll through and select every task on the bottom-most project without having to zoom the browser out.

#### What was happening

When a timesheet had 20+ rows and the last row pointed to a project with many tasks, the task-selector popover opened *below* the input — past the bottom of the viewport — and the inner task tree couldn't be scrolled into view. The workaround was to zoom the browser out with the mouse wheel.

### The fix

The popover is now viewport-aware:

- Opens **above** the input when there isn't enough space below, and flips back below when there is.
- **Re-adjusts** its position after the task tree finishes loading (both sync and async paths), so it adapts to the real content height instead of the empty initial height.
- **Closes on window scroll** alongside any open Select2 dropdowns inside it, so the popover doesn't drift away from its anchor.

**No new fields, settings, or permissions. No upgrade action required.**

*Release 51.7*
