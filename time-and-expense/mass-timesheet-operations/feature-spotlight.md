---
title: "Mass Timesheet Operations - Feature Spotlight"
type: "Feature Spotlight"
feature: "Mass Timesheet Operations"
category: "Time & Expense"
published: "2026-07-23"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ApyvKAC"
keywords: "mass timesheet operations, bulk edit timesheets Salesforce, move timesheet entries to another project, edit approved timesheets, change billable flag on time entries, Salesforce PSA timesheet management"
---

# Mass Timesheet Operations - Feature Spotlight

> Bulk-edit, move, and delete a whole team's logged time from one grid in Klient PSA — including fixing the Billable flag on approved time.

*Feature Spotlight · [Mass Timesheet Operations](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ApyvKAC)*

---

Klient Feature Spotlight

# Mass Timesheet Operations: Bulk-Edit, Move, and Clean Up a Whole Team's Logged Time From One Grid

Bulk-edit, move, and delete a team's timesheet entries from one grid in Klient PSA on Salesforce, even fixing the Billable flag on approved time.

Published on July 23, 2026

Mass Timesheet Operations is a bulk time-correction console in Klient PSA, the professional services automation solution built on Salesforce, designed for project managers, resource managers, and PSA administrators who need to edit, move, or delete a whole team's logged time from one grid, including approved time that has not yet been invoiced.

Every services team knows the cleanup problem. Hours land on the wrong project or task, notes are missing, or the Billable flag is wrong, and the mistake is usually discovered after the timesheets are approved. Until now, the only path was to reject every affected timesheet, edit the entries one week at a time, resubmit, and ask approvers to approve everything again. Teams have described spending around 15 minutes per project on a single correction, logging in as each user (including reactivating access for people who had left), or building custom automation that fails the moment an invoiced entry is touched. Some could not change a simple Billable checkbox at all.

Mass Timesheet Operations closes that gap. It lays out every resource's logged hours as a grid of people and dates, lets you select any block of entries, and applies your change in one operation: a new date, new notes, new hours, a different task or project, or a different Billable value. Invoiced time is protected everywhere, approved time keeps its approval status, and every commit is reviewed on a confirmation screen before anything is saved.

One naming note before you dive in: Mass Timesheet Operations is not the same feature as Mass Timesheet Approval. Mass Timesheet Operations is where you edit, move, and delete logged time. Mass Timesheet Approval (the **Timesheet Approval** tab) is where approvers approve or reject submitted time. Approvals continue to be handled in your existing approval screen.

## How Mass Timesheet Operations Puts a Whole Team's Logged Time on One Grid

Open **Mass Timesheet Operations** from the App Launcher and the screen presents a resource-by-date grid: one row per team member, one column per date period, hours in every cell. A **Logged** column totals each person's time and a **Total** footer sums the whole view, so you can see at a glance where the team's hours went before you change anything.

### Find the Time That Needs Fixing

Group the grid by **Day**, **Week**, or **Month**, choose how many periods to **Show**, page backward and forward through time, and jump back with the **Today** button. Filters narrow the view by **Project**, **Task**, **Team**, or **Resource**, and a **Show only resources with logged hours** toggle hides empty rows when you are focused on a specific project or task.

### Select Entries the Way You Select Spreadsheet Cells

Drag across cells to grab a block of entries, click or drag row and column headers to take whole people or whole dates, use the corner header to select the entire grid, and Ctrl/Cmd-click to add or remove individual cells. Press Esc to clear the selection. A right-click opens the context menu with two actions: **Edit / Move** and **Delete**.

### Bulk-Edit Everything in the Timesheet Split Editor

Choosing **Edit / Move** opens the Timesheet Split Editor, where every selected entry appears as its own row. From there, one pass covers the whole correction:

1. **Review the entries**: each row shows where the time came from; invoiced rows are greyed out and locked so billed time is never touched.
2. **Set only what should change**: the bulk edit panel offers **Date**, **Notes**, **Hours**, **Billable**, **Jira Issue Key**, and **Jira Summary**. Leave a field blank to keep it unchanged.
3. **Move time if needed**: pick a destination with **Move to project** and **Move to task**. If a resource has no assignment on the destination project, a prompt lets you set the bill rate, role, and dates for the new assignment.
4. **Stage the changes**: click **Apply to selected** to stage your edits across every selected row before anything is committed.
5. **Confirm with a full review**: click **Save changes** and a confirmation screen lists every entry with its old and new values. Nothing is saved until you confirm.

## Fix the Billable Flag on Approved Time Without Rejecting a Single Timesheet

Of all the corrections services teams ask for, the most stubborn has been the simplest looking one: the Billable checkbox. When approved hours carry the wrong Billable value, invoices are wrong, and the traditional fix meant unwinding the entire approval chain first.

Mass Timesheet Operations makes Billable a bulk-editable field. Select the entries, choose **Billable** or **Non-Billable** in the bulk edit panel (or **Keep existing** to leave it alone), and save. Entries whose Billable value changes are isolated onto their own timesheet detail, so billable and non-billable time never mix on one detail, and the approval status of approved entries is preserved. The confirmation screen spells out each flip, entry by entry, such as the Billable flag going from No to Yes, before you commit. Invoiced entries are skipped automatically, so billed data stays untouched.

## Key Benefits of Mass Timesheet Operations for PSA Teams on Salesforce

#### Corrections in Minutes, Not Afternoons

A correction that used to mean opening timesheets one at a time becomes a single select-edit-confirm pass across the whole team. No more logging in as each user or reopening access for people who have left.

#### Billing Data You Can Trust

Fix Billable values and move misplaced hours before invoicing, while invoiced time stays locked everywhere. Moved time adopts the destination assignment's bill rate using the same precedence as My Timesheets, so rates stay consistent.

#### Approvals Stay Intact

Approved entries can be edited, moved, or deleted with their approval status preserved, so approvers are never asked to re-approve work they already reviewed. Time off and holiday entries are excluded entirely and remain owned by the leave process.

## Correcting Mislogged Time: The Traditional Way vs. Mass Timesheet Operations

Picture a familiar scenario: a consultant logged three weeks of time to the wrong project, and half of it is already approved.

#### The Traditional Workflow

Fixing the time meant unwinding approvals first:

1. Reject every affected timesheet in the approval screen.
2. Ask each person to recall and correct their weeks, or log in as each user yourself.
3. Edit the entries one timesheet at a time.
4. Resubmit every week and chase approvers to approve it all again.
5. Re-check the Billable flag on every corrected entry before invoicing.

Around 15 minutes per project for one correction, approval history churned, and plenty of room for new errors along the way.

#### With Mass Timesheet Operations

The same correction is one pass on one screen:

1. Filter the grid to the project and resources involved, then select the entries.
2. Choose **Edit / Move**, pick the correct project and task, and adjust any fields that need it.
3. Review the confirmation screen and click **Confirm & save**.

One operation for the whole team. Approval status is preserved, invoiced entries are skipped automatically, and the bill rate follows the destination assignment.

### What Changes

Time correction stops being an approval-workflow problem. The approval screen goes back to doing approvals, and the reject, edit, and re-approve dance disappears along with the spreadsheets and custom automation teams built to avoid it.

Adoption is deliberate by design: users need the **Klient Mass Timesheet Operations** permission set, and holders can act on every team's time, so administrators decide exactly who gets the console. Once assigned, it is one App Launcher search away.

The result is a cleanup habit instead of a cleanup project. Mislogged hours, missing notes, and wrong Billable flags get fixed the day they are found, so timesheet data is already trustworthy when invoicing starts.

## Frequently Asked Questions About Mass Timesheet Operations

### What is the difference between Mass Timesheet Operations and Mass Timesheet Approval in Klient PSA?

Mass Timesheet Operations is the bulk editing console: edit, move, and delete logged time across a whole team. Mass Timesheet Approval (the **Timesheet Approval** tab) is where approvers approve or reject submitted time. Approvals are never performed on the operations grid.

### Can I edit or delete approved timesheet entries in Klient PSA?

Yes. On Mass Timesheet Operations, approved entries that have not yet been invoiced can be edited, moved, or deleted, and their approval status is preserved. Invoiced time is always protected. This removes the old reject, edit, and re-approve workaround.

### How do I change the Billable flag on approved time entries?

Select the entries on the grid, open the Timesheet Split Editor, choose **Billable** or **Non-Billable** in the bulk edit panel, and save. Entries whose Billable value changes are placed on their own timesheet detail so billable and non-billable time never mix on one detail, and approval status is preserved.

### What happens to the bill rate when I move time to a different project?

The moved time adopts the destination assignment's rate: a rate you typed, then the destination task rate, then the date-effective assignment rate, then the project assignment's rate, matching My Timesheets. If the resource has no assignment on the destination project, a prompt lets you set the rate (in the destination project's currency), role, and dates.

### Why are PTO and Holiday entries missing from the Mass Timesheet Operations grid?

They are excluded by design. Time off and holiday records are owned by the leave and holiday process, so the operations grid never edits, moves, or deletes them.

### Screenshots

![Resource-by-date timesheet grid showing logged hours per cell, Logged totals per user, Total footer row, and a drag-selected cell range](https://klient.com/wp-content/uploads/2026/07/mass-timesheet-operations-grid-cell-selection.png) ![Timesheet Split Editor modal listing timesheet splits with the bulk edit panel open: Date, Notes, Hours, Billable, Jira fields and move-to-task picker](https://klient.com/wp-content/uploads/2026/07/timesheet-split-editor-bulk-edit-billable.png) ![Confirm changes screen with per-split old to new diffs including a Billable No to Yes line and the Confirm and save button](https://klient.com/wp-content/uploads/2026/07/mass-timesheet-operations-confirm-changes.png)

Mass Timesheet Operations Feature Spotlight | Klient PSA
