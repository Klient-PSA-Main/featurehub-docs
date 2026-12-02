# Resource Planner

**Category:** Resource Management · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/feature-reference?featureName=Resource%20Planner)

> Plan, schedule, and optimize resource allocation across your project portfolio with Klient PSA's Resource Planner, built natively on Salesforce.

| Tab | Articles |
| --- | --- |
| [Feature Spotlight](#feature-spotlight) | 1 |
| [Quick Start Guide](#quick-start-guide) | 1 |
| [Feature Reference](#feature-reference) | 1 |
| [Admin Guide](#admin-guide) | 1 |
| [Release Notes](#release-notes) | 25 |
| [FAQ](#faq) | 9 |

## Feature Spotlight

- [Resource Planner - Salesforce Resource Planning and Allocation for PSA Teams](feature-spotlight.md) — Plan, schedule, and optimize resource allocation across your project portfolio with Klient PSA's Resource Planner, built natively on Salesforce.

## Quick Start Guide

- [Resource Planner - Quick Start Guide](quick-start.md) — Learn how to plan, schedule, and manage resource allocation across your project portfolio using the Resource Planner in Klient PSA. Covers 10 tasks from accessi

## Feature Reference

- [Resource Planner - Feature Reference](feature-reference.md) — Comprehensive reference for every Resource Planner capability across 11 categories: planner modes, views and timeline, filtering and search, assignment manageme

## Admin Guide

- [Resource Planner - Admin Guide](admin-guide.md) — Setup, configuration, and troubleshooting guide for Salesforce administrators. Covers permission sets, Klient Configuration settings, user configuration, status

## Release Notes

- [🔥💡 Resource Planner - Skill Filter with Filter Logic & Per-Skill Proficiency - Release Notes - 51.11.1](release-notes/resource-planner-skill-filter-with-filter-logic-and-per-skill-proficie.md) — Combine skills in the Resource Planner Skill(s) filter using your own filter logic — AND, OR and parentheses — plus a proficiency rule per skill.
- [🔥💡 Resource Planner - Multiple Resource Schedules - Release Notes - 51.11](release-notes/resource-planner-multiple-resource-schedules-release-notes-51-11.md) — A resource keeps one Work Schedule; Resource Schedules are dated overrides that replace it for a specific period, with capacity, availability, utilization, sche
- [💡 Resource Planner - Fields Below Resource Name - Release Notes - 51.11](release-notes/resource-planner-fields-below-resource-name-release-notes-51-11.md) — Admins choose which Project Resource fields appear beneath each resource's name and in the resource row tooltip on the Resource Planner, using a field set.
- [Resource Planner - Time Off & Holiday Warning on Multi-Day Assignments - Release Notes - 51.11](release-notes/resource-planner-time-off-and-holiday-warning-on-multi-day-assignments.md) — The Time Off and Holiday scheduling warning now covers multi-day task assignments, warning when any working day in the span is fully blocked by leave or a holid
- [Resource Planner - Start and End Time in Time-Based Scheduling - Release Notes - 51.11](release-notes/resource-planner-start-and-end-time-in-time-based-scheduling-release-n.md) — The Time Based Scheduling tab of the Resource Planner New Schedule modal now offers Start Time and End Time pickers, and applies those times to every day the sc
- [Resource Planner - Single-Day Custom Time Hours Fix - Release Notes - 51.11](release-notes/resource-planner-single-day-custom-time-hours-fix-release-notes-51-11.md)
- [Resource Planner - Partial-Day PTO Start and End Time - Release Notes - 51.11](release-notes/resource-planner-partial-day-pto-start-and-end-time-release-notes-51-1.md) — Time Off requests can now specify a Start Time and End Time for partial days, and the Resource Planner Hour View renders that time off across only those hours i
- [Resource Planner - Expand/Collapse Icon State Fix - Release Notes - 51.11](release-notes/resource-planner-expand-collapse-icon-state-fix-release-notes-51-11.md) — In the Resource Planner, the Expand All / Collapse All button now reflects the grid's actual state after you apply a filter or switch between the Planned, Sched
- [Resource Planner - Exclude Time Off from Allocation Totals - Release Notes - 51.11](release-notes/resource-planner-exclude-time-off-from-allocation-totals-release-notes.md) — A new Exclude Time Off from Totals toggle keeps Time Off and Holiday hours out of a resource's allocation totals in the Planned and Scheduled views, while the T
- [Resource Planner - Assignment Schedule Deletion Sync Fix - Release Notes - 51.11](release-notes/resource-planner-assignment-schedule-deletion-sync-fix-release-notes-5.md) — Deleting a Task Assignment Schedule in the Resource Planner now also removes the related Project Assignment Schedule.
- [Resource Planner - Assignment Hours Schedule Sync Fix - Release Notes - 51.11](release-notes/resource-planner-assignment-hours-schedule-sync-fix-release-notes-51-1.md) — Fixed: on Manual scheduling mode tasks, the Hours field on a Task Assignment now matches the total of its Task Assignment Schedules when schedules are added, ed
- [Resource Planner - Project Filter Access Fix - Release Notes - 51.9](release-notes/resource-planner-project-filter-access-fix-release-notes-51-9.md) — The Resource Planner Project filter now shows only projects you have an active project assignment on, instead of listing projects you aren't assigned to.
- [Resource Planner - Monthly Edit Fixed Duration Warning - Release Notes - 51.9](release-notes/resource-planner-monthly-edit-fixed-duration-warning-release-notes-51.md) — Editing hours from the Resource Planner monthly view on a Fixed Duration task now shows a clear message and is blocked, instead of silently saving a value that 
- [Resource Planner - Group by Role Colors - Release Notes - 51.9](release-notes/resource-planner-group-by-role-colors-release-notes-51-9.md) — The Resource Planner Group by Role view now color-codes role header rows using the same scheduling colors as individual resource rows, across all planner views.
- [Resource Planner - Expand/Edit After Edit Fix - Release Notes - 51.9](release-notes/resource-planner-expand-edit-after-edit-fix-release-notes-51-9.md) — In the Resource Planner grouped by project, editing a block of hours no longer causes the project's other assignments to disappear or become impossible to expan
- [Resource Planner - Empty Project Visibility Fix - Release Notes - 51.9](release-notes/resource-planner-empty-project-visibility-fix-release-notes-51-9.md) — In the Project Resource Planner, a project with no resource assignments now shows its row so you can add resources to it, instead of appearing blank.
- [Resource Planner - Closed Assignment Filter Fix - Release Notes - 51.9](release-notes/resource-planner-closed-assignment-filter-fix-release-notes-51-9.md) — When filtering the Resource Planner by project, resources whose project assignment is closed are no longer shown — only resources with active assignments appear
- [Resource Planner: Time-Based Scheduling Stale Hours Fix - Release Notes - 51.7](release-notes/resource-planner-time-based-scheduling-stale-hours-fix-release-notes-5.md) — Time-based scheduling no longer leaves stale hours on PTO and Holiday dates from prior schedules when re-scheduling with the Consider Timeoff/Holidays option en
- [Resource Planner - Sync Schedule PAS Preservation Fix - Release Notes - 51.7.1](release-notes/resource-planner-sync-schedule-pas-preservation-fix-release-notes-51-7.md) — Klient PSA 51.7.1 fix: Sync Project/Task Schedule no longer deletes Project Assignment Schedules on assignments without Task Assignment Schedules.
- [Resource Planner - Role View Preset Filters Fix - Release Notes - 51.7.1](release-notes/resource-planner-role-view-preset-filters-fix-release-notes-51-7-1.md) — Resource Planner 51.7.1 fix: preset filters now apply automatically when the planner loads in Group by Role view.
- [Resource Planner - Hide Holiday PTO Toggle and Row Height Fix - Release Notes - 51.7](release-notes/resource-planner-hide-holiday-pto-toggle-and-row-height-fix-release-no.md)
- [Resource Planner - Delete Scheduled Hours Rounding Fix - Release Notes - 51.7](release-notes/resource-planner-delete-scheduled-hours-rounding-fix-release-notes-51.md)
- [Resource Planner - Add Project Assignment Crash Fix - Release Notes - 51.7](release-notes/resource-planner-add-project-assignment-crash-fix-release-notes-51-7.md)
- [Resource Schedule](release-notes/resource-schedule.md) — Resource Schedules are dated overrides on a Project Resource that replace the resource's Work Schedule for a specific date range, defining the hours worked on e
- [Resource Planner - Release Notes](release-notes/resource-planner-release-notes.md) — The Resource Planner provides a comprehensive visual planning interface for allocating resources to projects, scheduling task assignments, and tracking utilizat

## FAQ

- [Can I export Resource Planner data to PDF, PNG, or spreadsheet format?](faq/can-i-export-resource-planner-data-to-pdf-png-or-spreadsheet-format.md) — The Resource Planner supports PDF and PNG export via the toolbar. Requires the Allow Gantt Export custom setting. CSV/Excel export is not natively available.
- [How do I configure the Resource Planner color coding for schedules and availability?](faq/how-do-i-configure-the-resource-planner-color-coding-for-schedules-and.md) — Threshold colors are in Klient Configuration custom settings. Status colors are configured via the Colour Mapping tab in the App Launcher.
- [How do I control who can edit schedules on the Resource Planner versus view-only access?](faq/how-do-i-control-who-can-edit-schedules-on-the-resource-planner-versus.md) — Read-only mode is controlled via the Enable Read Only Mode Resource Planner user setting or the Klient User Read Only permission set.
- [What is Time-Based Scheduling and how does it work on the Resource Planner?](faq/what-is-time-based-scheduling-and-how-does-it-work-on-the-resource-pla.md) — Time-Based Scheduling lets you specify hours per week/month. The system auto-calculates daily hours from the resource's Work Schedule.
- [What is the difference between Planned, Scheduled, Utilization, and Availability views?](faq/what-is-the-difference-between-planned-scheduled-utilization-and-avail.md) — Planned = PAS (project-level allocation), Scheduled = TAS (task-level work), Utilization = percentage metrics, Availability = remaining capacity. Sync is one-wa
- [Why are Holiday Schedules or Time Off not showing on the Resource Planner?](faq/why-are-holiday-schedules-or-time-off-not-showing-on-the-resource-plan.md) — Holiday Schedule records have date ranges that expire. Renew annually. Time Off display is controlled by the Include PTO in Utilization custom setting.
- [Why are assignments not showing on the Resource Planner even though scheduled hours exist?](faq/why-are-assignments-not-showing-on-the-resource-planner-even-though-sc.md) — Check the Hide Empty Rows toggle and the Date Reside custom settings which filter out assignments outside the visible timeline.
- [Why does my Project Assignment Schedule (PAS) not match my Task Assignment Schedule (TAS)?](faq/why-does-my-project-assignment-schedule-pas-not-match-my-task-assignme.md) — Sync Schedules is one-way: TAS → PAS. PAS edits do not flow to TAS. Always schedule at the TAS (task) level to keep both in sync.
- [Why is a project or resource missing from the Resource Planner?](faq/why-is-a-project-or-resource-missing-from-the-resource-planner.md) — Projects and resources must have active Project Assignments to appear on the Resource Planner. Check filters, Exclude from Planner flag, and Date Reside setting
