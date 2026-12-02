# My Timesheets

**Category:** Time & Expense · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/feature-reference?featureName=My%20Timesheets)

> Track billable and non-billable hours with Klient PSA My Timesheets. Enter time weekly, submit for approval, and manage your project hours directly in Salesforce.

| Tab | Articles |
| --- | --- |
| [Feature Spotlight](#feature-spotlight) | 1 |
| [Quick Start Guide](#quick-start-guide) | 1 |
| [eLearning](#elearning) | 1 |
| [Feature Reference](#feature-reference) | 1 |
| [Admin Guide](#admin-guide) | 1 |
| [Release Notes](#release-notes) | 14 |
| [FAQ](#faq) | 9 |

## Feature Spotlight

- [My Timesheets: Weekly Time Tracking for Salesforce PSA](feature-spotlight.md) — Track billable and non-billable hours with Klient PSA My Timesheets. Enter time weekly, submit for approval, and manage your project hours directly in Salesforc

## Quick Start Guide

- [My Timesheets - Quick Start Guide](quick-start.md) — Get started with My Timesheets in 5 minutes. Learn to navigate the grid, enter hours, add notes, and submit your weekly timesheet for approval.

## eLearning

- [My Timesheets - eLearning](elearning.md) — Interactive course on My Timesheets: reading the weekly grid and its metrics, filling a week fast with Copy From Previous Week and Copy From Schedule, reshaping

## Feature Reference

- [My Timesheets - Feature Reference](feature-reference.md) — Comprehensive reference for all 21 My Timesheets capabilities including grid interface, 8 toolbar toggles, Comments Mode, Submit/Recall, and 50+ custom settings

## Admin Guide

- [My Timesheets - Admin Guide](admin-guide.md) — Setup, configuration, and troubleshooting guide for My Timesheets. Covers permission sets, custom settings hierarchy, toolbar toggles, approval process, and 50+

## Release Notes

- [💡 My Timesheets - Group Rows by Project - Release Notes - 51.11](release-notes/my-timesheets-group-rows-by-project-release-notes-51-11.md)
- [My Timesheets - Re-submit Rejected Times with Hide Weekends Fix - Release Notes - 51.11](release-notes/my-timesheets-re-submit-rejected-times-with-hide-weekends-fix-release.md) — Re-submitting a rejected time entry with Hide Weekends active now saves the hours you entered instead of deleting the entry or using an adjacent day.
- [My Timesheets - Empty Timesheet Cleanup on Project Change - Release Notes - 51.11](release-notes/my-timesheets-empty-timesheet-cleanup-on-project-change-release-notes.md) — Changing the project or task on a timesheet row no longer leaves an empty zero-hour weekly timesheet behind.
- [My Timesheets - Editing Approved Time Off and Holiday Dates Fix - Release Notes - 51.11](release-notes/my-timesheets-editing-approved-time-off-and-holiday-dates-fix-release.md) — Editing an approved Time Off record or Holiday Date with hours in an approved timesheet no longer fails, and rebuilt entries keep their approved status.
- [My Timesheet - Comments Mode Task Required Setting Fix - Release Notes - 51.11](release-notes/my-timesheet-comments-mode-task-required-setting-fix-release-notes-51.md) — Fixed: Comments Mode on My Timesheet now honors the Task Required timesheet configuration setting, so you can save comments without a task when tasks aren't req
- [My Timesheets - Holiday Cross-Month Split Validation Fix - Release Notes - 51.9](release-notes/my-timesheets-holiday-cross-month-split-validation-fix-release-notes-5.md)
- [My Timesheets - Approved Split Validation Custom Flow Fix - Release Notes - 51.9](release-notes/my-timesheets-approved-split-validation-custom-flow-fix-release-notes.md) — Release 51.9 bug fix: the validation that blocks edits to Timesheet Details with approved Timesheet Splits no longer errors on legitimate Daily Rate updates mad
- [My Timesheet - Resource Filter Missing Team Members Fix - Release Notes - 51.9](release-notes/my-timesheet-resource-filter-missing-team-members-fix-release-notes-51.md)
- [My Timesheets - Timesheet Project Change Lock - Release Notes - 51.7](release-notes/my-timesheets-timesheet-project-change-lock-release-notes-51-7.md) — Release 51.7 bug fix: changing the Project on a saved Timesheet record is now blocked to prevent orphaned Timesheet Details and Splits that corrupted hour rollu
- [My Timesheet - Task Selector Scroll Fix - Release Notes - 51.7](release-notes/my-timesheet-task-selector-scroll-fix-release-notes-51-7.md)
- [My Timesheet - Save With No Changes Stuck Loading Fix - Release Notes - 51.7](release-notes/my-timesheet-save-with-no-changes-stuck-loading-fix-release-notes-51-7.md)
- [My Timesheet - PAS Total Column Fix - Release Notes - 51.7](release-notes/my-timesheet-pas-total-column-fix-release-notes-51-7.md)
- [My Timesheets - Start/End Date Picker Fix - Release Notes - 51.6.5](release-notes/my-timesheets-start-end-date-picker-fix-release-notes-51-6-5.md) — Fixes corrupted week start/end dates on My Timesheets when navigating between weeks, preventing timesheet duplication and data integrity issues.
- [My Timesheets - Release Notes](release-notes/my-timesheets-release-notes.md) — Release Notes for My Timesheets, the desktop weekly time entry interface in Klient PSA featuring 21 sub-features, 8 toolbar toggles, and 50+ custom settings.

## FAQ

- [Can I view and edit timesheets for other team members?](faq/can-i-view-and-edit-timesheets-for-other-team-members.md) — Yes, managers can use the Resource Picklist at the top of My Timesheets to select another resource. This is controlled by Enable_Project_Manager_Picklist and En
- [How do I add custom fields to the My Timesheets grid?](faq/how-do-i-add-custom-fields-to-the-my-timesheets-grid.md) — Custom fields are added via the Krow__Timesheet_Detail_Fieldset field set on the Timesheet Detail object. Navigate to Setup, find the Krow__Timesheet_Detail__c 
- [How do I delete rows from My Timesheets that were copied from last week?](faq/how-do-i-delete-rows-from-my-timesheets-that-were-copied-from-last-wee.md) — Click the kebab menu (three dots) on the row and select Delete Row. Rows for completed tasks copied via Copy From Previous Week may appear greyed out but can st
- [How do I log time against a milestone on My Timesheets?](faq/how-do-i-log-time-against-a-milestone-on-my-timesheets.md) — A milestone is a task with Milestone? ticked, so you log time on it like any other task: Add Row, pick the project and the milestone, enter hours, Save.
- [How do I submit timesheets for multiple projects at once?](faq/how-do-i-submit-timesheets-for-multiple-projects-at-once.md) — Click Submit to send all rows for the current week together. Each project creates a separate Timesheet record, so approvers receive one request per project. Fai
- [What do the SCH, BILL, and VAR columns mean on My Timesheets?](faq/what-do-the-sch-bill-and-var-columns-mean-on-my-timesheets.md) — SCH = Scheduled billable hours for your assignment. BILL = Billable hours logged so far. VAR = Remaining variance (SCH minus BILL). These columns are controlled
- [Why are 0-hour timesheet rows being submitted to my approvers?](faq/why-are-0-hour-timesheet-rows-being-submitted-to-my-approvers.md) — Klient does not auto-delete 0-hour rows. This happens when Copy From Previous Week creates rows that the user does not log time against. Configure your Approval
- [Why can't I see certain projects or tasks on My Timesheets?](faq/why-can-t-i-see-certain-projects-or-tasks-on-my-timesheets.md) — Project and task visibility depends on your Project Assignment being active, the Close Time Entry flag being FALSE at all levels (Project, Assignment, Task), an
- [Why is my utilization percentage incorrect on My Timesheets?](faq/why-is-my-utilization-percentage-incorrect-on-my-timesheets.md) — Utilization is calculated from your Work Schedule and logged hours for the week. Check that your Work Schedule is correctly assigned, that billable vs non-billa
