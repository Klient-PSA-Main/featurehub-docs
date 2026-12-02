# Mass Timesheet Operations

**Category:** Time & Expense · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Mass%20Timesheet%20Operations)

> Bulk-edit, move, and delete a whole team's logged time from one grid in Klient PSA — including fixing the Billable flag on approved time.

| Tab | Articles |
| --- | --- |
| [Feature Spotlight](#feature-spotlight) | 1 |
| [Quick Start Guide](#quick-start-guide) | 1 |
| [eLearning](#elearning) | 1 |
| [Feature Reference](#feature-reference) | 1 |
| [Admin Guide](#admin-guide) | 1 |
| [Release Notes](#release-notes) | 10 |
| [FAQ](#faq) | 6 |

## Feature Spotlight

- [Mass Timesheet Operations - Feature Spotlight](feature-spotlight.md) — Bulk-edit, move, and delete a whole team's logged time from one grid in Klient PSA — including fixing the Billable flag on approved time.

## Quick Start Guide

- [Mass Timesheet Operations - Quick Start Guide](quick-start.md) — Five quick tasks to bulk-edit, move, and delete team time in Mass Timesheet Operations — from opening the grid to confirming changes.

## eLearning

- [Mass Timesheet Operations - eLearning](elearning.md) — Interactive course on Mass Timesheet Operations: the resource-by-date grid and spreadsheet-style selection, bulk editing where blank means unchanged, moving tim

## Feature Reference

- [Mass Timesheet Operations - Feature Reference](feature-reference.md) — Comprehensive reference for Mass Timesheet Operations: grid, Split Editor, Billable editing, moves, rate precedence, delete rollups, rules, and configuration.

## Admin Guide

- [Mass Timesheet Operations - Admin Guide](admin-guide.md) — Setup guide for Mass Timesheet Operations: permission set, tab, Split Editor field set (Billable column), behavior settings, and troubleshooting.

## Release Notes

- [Mass Timesheet Operations - Parent Task and Project Order in the Task List - Release Notes - 51.12](release-notes/mass-timesheet-operations-parent-task-and-project-order-in-the-task-li.md) — Before, tasks with the same name looked identical in the Mass Timesheet Operations task list. Now each task shows its parent task on a second line, so you can t
- [🔥 Mass Timesheet Operations - Editable Billable Flag - Release Notes - 51.11](release-notes/mass-timesheet-operations-editable-billable-flag-release-notes-51-11.md) — Administrators can now correct the Billable flag on selected timesheet entries in the Split Editor, including already-approved time, without rejecting and re-ap
- [Mass Timesheet Operations - Moving Time to Unassigned Projects Fix - Release Notes - 51.11](release-notes/mass-timesheet-operations-moving-time-to-unassigned-projects-fix-relea.md) — Moving timesheet entries to a project or task the resource is not assigned to no longer fails with a system limit error; the missing assignments are now created
- [Mass Timesheet Operations - Interface Refinements - Release Notes - 51.11](release-notes/mass-timesheet-operations-interface-refinements-release-notes-51-11.md) — The Split Editor Notes column can now be narrowed below its content width, and the Mass Timesheet Operations tab now ships in the Klient PSA and Klient Lightnin
- [Mass Timesheet Operations - Release Notes - 51.9](release-notes/mass-timesheet-operations-release-notes-51-9.md) — Bulk-edit, re-task, and delete a whole team's logged time from a single resource-by-date grid, with day/week/month views and a multi-line Timesheet Split Editor
- [Mass Timesheet Operations - Jira Splits Merge Fix - Release Notes - 51.9.3](release-notes/mass-timesheet-operations-jira-splits-merge-fix-release-notes-51-9-3.md) — When moving multiple timesheet splits to the same task and week, splits with different Jira tickets are now kept separate instead of merged, preserving each tic
- [Mass Timesheet Operations - Fixes & Refinements - Release Notes - 51.9.1](release-notes/mass-timesheet-operations-fixes-and-refinements-release-notes-51-9-1.md) — A round of fixes and refinements to Mass Timesheet Operations covering bill rates, multi-currency moves, PTO/Holiday handling, and edge cases when moving or edi
- [Mass Timesheet Operations - Delete Rollup & Rate Precedence Fixes - Release Notes - 51.9.5](release-notes/mass-timesheet-operations-delete-rollup-and-rate-precedence-fixes-rele.md) — Deleting entries now recomputes project/assignment actuals and resource utilization; the move task list respects the Disable Milestone setting; and cross-projec
- [Mass Timesheet Operations - Cross-Project Bill Rate Fix - Release Notes - 51.9.4](release-notes/mass-timesheet-operations-cross-project-bill-rate-fix-release-notes-51.md) — A split moved to a different project now always uses the destination project assignment's bill rate — even when it is 0 or blank — instead of keeping the source
- [Mass Timesheet Operations - Access & Task Selection Fixes - Release Notes - 51.9.2](release-notes/mass-timesheet-operations-access-and-task-selection-fixes-release-note.md) — Mass Timesheet Operations refinements: authorized users can operate across all teams/resources, completed tasks follow the Disable Completed Tasks setting as mo

## FAQ

- [Can I edit or delete approved timesheet entries in Klient PSA?](faq/can-i-edit-or-delete-approved-timesheet-entries-in-klient-psa.md) — Yes, on the Mass Timesheet Operations tab, which needs the Klient Mass Timesheet Operations (Krow__Mass_Timesheet_Approvals) permission set.
- [What happens to the bill rate when I move time to a different project?](faq/what-happens-to-the-bill-rate-when-i-move-time-to-a-different-project.md) — Time moved to a different project takes its bill rate from the destination project, not from the source project.
- [What is the difference between Mass Timesheet Operations and Mass Timesheet Approval in Klient PSA?](faq/what-is-the-difference-between-mass-timesheet-operations-and-mass-time.md) — Mass Timesheet Operations is the tab for bulk-editing logged time: you edit, move and delete time entries across a whole team.
- [Why are PTO and Holiday entries missing from the Mass Timesheet Operations grid?](faq/why-are-pto-and-holiday-entries-missing-from-the-mass-timesheet-operat.md) — They are left out by design: time off (PTO) and holiday entries belong to the leave and holiday process, so Mass Timesheet Operations never shows, edits, moves 
- [Why did my edited entries end up on separate timesheet details?](faq/why-did-my-edited-entries-end-up-on-separate-timesheet-details.md) — Mass Timesheet Operations puts edited time on a separate timesheet detail, or a new timesheet, to keep approval status, the Billable flag and same-day entries a
- [Why don’t I see the Mass Timesheet Operations tab?](faq/why-don-t-i-see-the-mass-timesheet-operations-tab.md) — The tab is granted by the Klient Mass Timesheet Operations (Krow__Mass_Timesheet_Approvals) permission set.
