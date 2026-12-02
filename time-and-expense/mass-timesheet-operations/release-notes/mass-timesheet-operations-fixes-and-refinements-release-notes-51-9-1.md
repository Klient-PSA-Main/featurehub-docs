---
title: "Mass Timesheet Operations - Fixes & Refinements - Release Notes - 51.9.1"
type: "Release Notes"
feature: "Mass Timesheet Operations"
category: "Time & Expense"
published: "2026-06-30"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AZ1JKAW"
keywords: "mass timesheet operations, bill rate, project assignment, multi-currency, PTO holiday, archived project, closed for time entry, ghost split, timesheet split editor, patch"
---

# Mass Timesheet Operations - Fixes & Refinements - Release Notes - 51.9.1

> A round of fixes and refinements to Mass Timesheet Operations covering bill rates, multi-currency moves, PTO/Holiday handling, and edge cases when moving or editing splits.

*Release Notes · [Mass Timesheet Operations](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AZ1JKAW)*

---

Release 51.9.1 — Fix

# Mass Timesheet Operations: Fixes & Refinements

**Fixed:** A round of corrections and refinements to Mass Timesheet Operations based on early-adopter feedback — covering bill rates, multi-currency moves, PTO/Holiday handling, and edge cases when moving or editing splits.

- PTO and Holiday entries are now excluded from the grid and the Split Editor.
- Bill Rate is now read-only and always sourced from the resource's Project Assignment, with a **Sync Bill Rate From Current PA** action; moving a split to another project pulls the rate and currency from that project's assignment.
- When filtering by project or task, a new toggle hides resources with no logged hours.
- Moving a split to an **archived project** or a task **closed for time entry** is now blocked.
- Bill Rate displays in the entry's own currency (no more hard-coded "$"), and negative bill rates are rejected.
- Editing a split's hours to **0** now deletes it instead of leaving a zero-hour "ghost" record.
- Switching between Day / Week / Month now centers on the current period (today-aware), matching the Resource Planner.
- Cross-project and task-only moves now carry the correct Billable flag, currency, Project Role, Account, and Project Assignment to the new records.

*Release 51.9.1*
