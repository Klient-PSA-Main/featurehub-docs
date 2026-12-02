# Timesheet Approval

**Category:** Time & Expense · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Timesheet%20Approval)

> Approve timesheets in bulk with Klient PSA Mass Timesheet Approval tool. Configurable filters, split-level approval, recall workflows, and PTO integration for Salesforce.

| Tab | Articles |
| --- | --- |
| [Feature Spotlight](#feature-spotlight) | 1 |
| [Quick Start Guide](#quick-start-guide) | 1 |
| [Feature Reference](#feature-reference) | 1 |
| [Admin Guide](#admin-guide) | 1 |
| [Release Notes](#release-notes) | 6 |
| [FAQ](#faq) | 9 |

## Feature Spotlight

- [Timesheet Approval - Feature Spotlight](feature-spotlight.md) — Approve timesheets in bulk with Klient PSA Mass Timesheet Approval tool. Configurable filters, split-level approval, recall workflows, and PTO integration for S

## Quick Start Guide

- [Timesheet Approval - Quick Start Guide](quick-start.md) — Get started with Timesheet Approval in Klient PSA. Learn how to submit timesheets for approval, recall submitted entries, and use Mass Approval to efficiently r

## Feature Reference

- [Timesheet Approval - Feature Reference](feature-reference.md) — Comprehensive reference for all Timesheet Approval capabilities in Klient PSA. Covers submission, mass approval, split-level approval, recall, delegation, email

## Admin Guide

- [Timesheet Approval - Admin Guide](admin-guide.md) — Step-by-step admin guide for configuring timesheet approval in Klient PSA, including sharing settings, approval behavior, split-level approval, mass approval co

## Release Notes

- [Timesheet Approval - Re-submitted Time Approval Fix - Release Notes - 51.12](release-notes/timesheet-approval-re-submitted-time-approval-fix-release-notes-51-12.md) — With approval by splits turned on, re-submitted rejected time now goes back to the approver as Submitted, instead of getting stuck with nobody asked to approve 
- [💡 Timesheet Approval - Task Column on Mass Approval Screen - Release Notes - 51.11](release-notes/timesheet-approval-task-column-on-mass-approval-screen-release-notes-5.md) — The Timesheet Mass Approval screen now has a Task column showing the task name(s) for each entry, in both views.
- [Timesheet Approval - Scheduled Hours on Mass Approval (By Split) - Release Notes - 51.11](release-notes/timesheet-approval-scheduled-hours-on-mass-approval-by-split-release-n.md) — The split-level Mass Timesheet Approval screen now shows each split's scheduled hours next to its actual hours.
- [Timesheet Approval - Sort by Column and Group - Release Notes - 51.9](release-notes/timesheet-approval-sort-by-column-and-group-release-notes-51-9.md) — Release 51.9 — the Timesheet Approval screen now supports flexible sorting: independently on any field column, by any group-by label, and by Project Name.
- [Timesheet Approval - "Today" Button Date Fix (French Locale) - Release Notes - 51.9](release-notes/timesheet-approval-today-button-date-fix-french-locale-release-notes-5.md) — Fixes the Timesheet Approval date picker setting dates to December 31, 1969 when clicking Today in the French locale. Today's date now applies for all user lang
- [Timesheet Approval - Release Notes](release-notes/timesheet-approval-release-notes.md) — Release notes for Timesheet Approval in Klient PSA. Mass approval tool, split-level approval, configurable workflows, recall and resubmission, PTO integration.

## FAQ

- [Can approved Time-Off automatically approve the corresponding timesheet entries?](faq/can-approved-time-off-automatically-approve-the-corresponding-timeshee.md) — Approved Time-Off records create Timesheet Splits automatically, but those splits do not inherit the 'Approved' status by default. To achieve auto-approval for 
- [How can I edit a locked approved Timesheet?](faq/how-can-i-edit-a-locked-approved-timesheet.md) — A System Administrator or a user with Modify All on Timesheets can edit the locked Timesheet record, but nobody, administrators included, can change a Timesheet
- [How do I add a new approver to the Timesheet Approval process?](faq/how-do-i-add-a-new-approver-to-the-timesheet-approval-process.md) — Adding a user to a Permission Set alone is not enough to make them an approver. You must also add them as an approver in the Salesforce Approval Process steps. 
- [How do I reduce the number of approval notification emails sent to managers?](faq/how-do-i-reduce-the-number-of-approval-notification-emails-sent-to-man.md) — Klient PSA creates one Timesheet per project per week, so a resource working on 7 projects generates 7 separate Salesforce approval request emails to their mana
- [How do I resubmit a rejected timesheet when using Split-level approval?](faq/how-do-i-resubmit-a-rejected-timesheet-when-using-split-level-approval.md) — When using Split-level approval, rejected splits can be resubmitted using the dedicated 'Re-submit' button, not the general Submit button. If you use the genera
- [Is there a way to ‘unsubmit’ or ‘unapprove’ a timesheet?](faq/is-there-a-way-to-unsubmit-or-unapprove-a-timesheet.md) — You can unsubmit a timesheet with Recall on My Timesheets, but there’s no button to unapprove one: an administrator has to change its Approval Status.
- [What happens to in-flight timesheets when a resource's manager changes?](faq/what-happens-to-in-flight-timesheets-when-a-resource-s-manager-changes.md) — Nothing moves automatically: a timesheet that is already submitted stays with the approver it was assigned to at submission, until it is approved, rejected, rec
- [What is the difference between Timesheet-level and Timesheet Split-level approval?](faq/what-is-the-difference-between-timesheet-level-and-timesheet-split-lev.md) — Timesheet-level approval approves the entire weekly timesheet for a project as one unit. This is the default behavior. Split-level approval approves individual 
- [Why can't I see my own timesheets in the Timesheet Mass Approval tool?](faq/why-can-t-i-see-my-own-timesheets-in-the-timesheet-mass-approval-tool.md) — By default, users cannot see their own timesheets in the Mass Timesheet Approval tool, even if they have approval permissions. To enable self-approval, an admin
