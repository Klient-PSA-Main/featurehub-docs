---
title: "Mass Timesheet Operations - eLearning"
type: "eLearning"
feature: "Mass Timesheet Operations"
category: "Time & Expense"
published: "2026-10-14"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Aq3lKAC"
keywords: "mass timesheet operations, bulk edit timesheets Salesforce, move timesheet entries to another project, edit approved timesheets, change billable flag on time entries, Salesforce PSA timesheet management"
---

# Mass Timesheet Operations - eLearning

> Interactive course on Mass Timesheet Operations: the resource-by-date grid and spreadsheet-style selection, bulk editing where blank means unchanged, moving time across projects with the bill-rate prompt, the three prote

*eLearning · [Mass Timesheet Operations](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Aq3lKAC)*

---

Mass Timesheet Operations is the console for fixing logged time at scale: a whole team's hours in one grid, selected like a spreadsheet, edited, moved or deleted in bulk, with a review screen before anything is saved.

The rules around it matter as much as the buttons, so this course follows the work in order: find the time, select it, check what is protected, change it, review it.

## In this course you'll learn

- Find and select exactly the entries you need
- Know which time is locked, excluded or editable
- Bulk edit, and what a blank field means
- Flip Billable on approved time and move time to another task or project
- What happens to bill rates when time moves
- Why every change is reviewed first, and who should hold the access

## What Mass Timesheet Operations Does

Sooner or later someone logs time on the wrong project, the wrong day, or as Billable when it was not. Once time is approved the timesheet is locked, and fixing entries one by one is slow. This screen is built for that job.

It shows logged time as one grid, **one row per resource and one column per date period**. Select a block, then **edit**, **move** or **delete** it in one pass. Nothing is written until you confirm on a review screen.

💡 Click any image to open it full screen, or use the **Go wide** button at the top of the course to give every image the full width of your screen.

The destination of the whole course: a block of cells selected and ready to act on.

![The Mass Timesheet Operations grid with a block of cells selected across several resources and dates, ready for the right-click menu](https://klient.com/wp-content/uploads/2026/10/mass-timesheet-operations-e1-grid-block-selected-scaled.png)

### This is not where you approve time

This is not **Mass Timesheet Approval** (the Timesheet Approval tab). This console never approves anything: it corrects time already logged. For approvals, see 🎓 [Understanding Approval Processes - eLearning](https://krowsoftware.my.site.com/featurehub/elearning?urlName=understanding-approvals-elearning).

*A real use case: Roxanne finds a week of Jenny's onboarding calls logged on the wrong project. She selects the entries, moves them and confirms, in a few minutes.*

## Reading the Grid, and Narrowing First

Open **Mass Timesheet Operations** from the App Launcher. Each resource gets a row, each date period a column, and each cell the hours logged. **Logged** totals a row and the **Total** row totals each column.

Nine outlined areas below, from the top of the screen down. Click each one.

![Mass Timesheet Operations grid, Sep 28 to Oct 4 2026, with filters, Jenny Red and Roxanne Green hours, Logged and Total](https://klient.com/wp-content/uploads/2026/10/mass-timesheet-operations-e2-grid-overview-scaled.png)

**Today** — jumps back to the current period; the arrows page one period at a time.

**Group by** — switches the date columns between **Day**, **Week** and **Month**.

**Show** — how many periods are visible: 7 days, 8 weeks or 6 months by default, up to 365, 52 or 12.

**Project filter** — a searchable multi-select. Task, Team and Resource work the same way.

**Resource filter** — your picks appear as removable chips.

**User** — the corner header. Clicking it selects the entire grid.

**Logged** — each resource's total across the loaded period.

**Empty cell** — a dot means that resource logged no time in that period.

**Total** — the footer row, summing each date column.

- **Today** — jumps back to the current period; the arrows page one period at a time.
- **Group by** — switches the date columns between **Day**, **Week** and **Month**.
- **Show** — how many periods are visible: 7 days, 8 weeks or 6 months by default, up to 365, 52 or 12.
- **Project filter** — a searchable multi-select. Task, Team and Resource work the same way.
- **Resource filter** — your picks appear as removable chips.
- **User** — the corner header. Clicking it selects the entire grid.
- **Logged** — each resource's total across the loaded period.
- **Empty cell** — a dot means that resource logged no time in that period.
- **Total** — the footer row, summing each date column.

### Narrow first, then select

The grid loads up to **20,000 timesheet splits**. Past that you see **Too much data to load**: narrow by Project, Task or Resource, or shorten the period. If nothing matches, the grid says **No resources found**.

The filters are **Project**, **Task**, **Team** and **Resource**; **Clear all** empties one. **Show only resources with logged hours** hides empty rows. It appears only while a Project or Task filter is active, and switches on by itself when you set one without a Team or Resource filter.

![Animation: filtering the grid to one project, turning on the logged-hours toggle and switching Group by from Day to Week](https://klient.com/wp-content/uploads/2026/10/mass-timesheet-operations-e3-filter-week-view.webp)

Pick a project, switch on Show only resources with logged hours, then change Group by from Day to Week for a wider view.

*A real use case: before a month-end cleanup, Roxanne filters to one project, groups by Week and shows 8 weeks. The grid shrinks to the few people who logged time there.*

## Selecting the Time

Whatever is selected when you act is what gets edited, moved or deleted. Selecting works like a spreadsheet:

- **Drag across cells** to select a rectangular block of entries
- **Click or drag the resource names** (row headers) to take whole resources, or **the date headers** (column headers) to take whole columns
- **Click the User corner** to select the entire grid
- **Ctrl-click** (Windows) or **Cmd-click** (Mac) to add or remove single cells
- Press **Esc** to clear the selection and start again

Then **right-click the selection**. The menu header summarises the pick (for example two users by four columns, eight cells) and offers **Edit / Move**, which opens the Timesheet Split Editor, and **Delete**.

![Animation: dragging across eight grid cells and right-clicking to open the Edit / Move and Delete menu](https://klient.com/wp-content/uploads/2026/10/mass-timesheet-operations-e4-select-cells-menu.webp)

Drag across two resources and four date columns, then right-click: the menu header counts the selection and offers Edit / Move and Delete.

Read that count first. If it is larger than you meant, press Esc and select again.

*A real use case: a holiday was logged on the wrong Monday for a whole team. Roxanne clicks that Monday's header to take every resource's time, right-clicks and chooses Edit / Move.*

## What You Can and Cannot Touch

After **Edit / Move** the **Timesheet Split Editor** opens, one row per selected timesheet split, so you see exactly what you are about to change. The columns are Notes, Date, Hours, From (Task / Project), Resource, Status, Bill Rate and Amount. You can reorder, sort and resize them, and an administrator can add more, such as Billable, through the Mass Timesheet Operations Fieldset.

Read the **Status** column first. Three rules apply to every edit, move, delete and rate sync:

- **Invoiced time is locked.** The row is greyed with a padlock (**Invoiced time cannot be edited**) and every operation skips it.
- **PTO and Holiday never appear.** They belong to the leave and holiday process.
- **Approved time is editable.** Approved, not yet invoiced, rows can be edited, moved and deleted, and keep their Approved status.

Five outlined areas below. Click each one.

![Timesheet Split Editor with Saved and Approved rows selected and greyed, locked Invoiced rows with padlock icons](https://klient.com/wp-content/uploads/2026/10/mass-timesheet-operations-e5-split-editor-locked-rows-scaled.png)

**Status column** — a read-only lifecycle badge on every row.

**Saved** — saved, not submitted. Editable here.

**Approved** — approved, and still editable here until it is invoiced.

**Invoiced** — a padlock badge: billed and locked.

**Locked rows** — greyed rows cannot be edited, moved, deleted or rate-synced. They are skipped, not silently changed.

- **Status column** — a read-only lifecycle badge on every row.
- **Saved** — saved, not submitted. Editable here.
- **Approved** — approved, and still editable here until it is invoiced.
- **Invoiced** — a padlock badge: billed and locked.
- **Locked rows** — greyed rows cannot be edited, moved, deleted or rate-synced. They are skipped, not silently changed.

### Decide before you select

#### A block I selected includes both Approved and Invoiced rows. What happens?

Approved rows are processed and Invoiced rows are skipped. The confirmation screen gives the skipped count before you commit.

#### I need to correct time that has already been invoiced.

This console will not do it: invoiced time is a financial record. The supported route is in the FAQ at the end of this course.

#### Time off for my team sits in the same weeks as the time I am fixing.

It never appears on the grid or in the editor, so it cannot be caught in your selection.

*A real use case: before Timothy in accounting invoices the month, Roxanne opens the editor on the whole month, sees the padlocked rows, and corrects only the approved rows still open.*

## Bulk Editing, and What Blank Means

In the editor, tick the rows to change (the footer counts them, for example **9 of 24 timesheet splits selected**), then open **Bulk edit / move** and choose **Edit / Move**. The panel is headed **Bulk edit N rows** with the rule that matters most: **leave a field blank to keep it unchanged**.

That rule makes bulk editing safe: an empty Notes or Hours does not wipe anything, so you can change one attribute across a hundred different entries. Eleven outlined areas below. Click each one.

![Split Editor bulk edit panel for 9 rows: Date, Notes, Hours, Billable, Jira fields, Move to project and task](https://klient.com/wp-content/uploads/2026/10/mass-timesheet-operations-e6-bulk-edit-panel-scaled.png)

**Bulk edit N rows** — the panel title, repeating the keep-blank rule.

**Date** — sets one date on every selected row. Reads Keep existing until you choose.

**Notes** — replaces the notes on every selected row.

**Hours** — changes hours in quarter-hour steps. A value of 0 deletes the entries on save.

**Billable** — a dropdown with Keep existing, Billable and Non-Billable. It also works on approved time.

**Jira Issue Key** — updates the ticket reference, up to 25 characters.

**Jira Summary** — updates the ticket summary, up to 255 characters.

**Move to project** — optional. Narrows the task list. See the moving lesson.

**Move to task** — type to search for the destination task, or leave it on Keep current task.

**Apply to selected** — stages the values on the selected rows. Nothing is saved yet.

**Cancel** — closes the panel without staging anything.

- **Bulk edit N rows** — the panel title, repeating the keep-blank rule.
- **Date** — sets one date on every selected row. Reads Keep existing until you choose.
- **Notes** — replaces the notes on every selected row.
- **Hours** — changes hours in quarter-hour steps. A value of 0 deletes the entries on save.
- **Billable** — a dropdown with Keep existing, Billable and Non-Billable. It also works on approved time.
- **Jira Issue Key** — updates the ticket reference, up to 25 characters.
- **Jira Summary** — updates the ticket summary, up to 255 characters.
- **Move to project** — optional. Narrows the task list. See the moving lesson.
- **Move to task** — type to search for the destination task, or leave it on Keep current task.
- **Apply to selected** — stages the values on the selected rows. Nothing is saved yet.
- **Cancel** — closes the panel without staging anything.

### Stage, repeat, then save

**Apply to selected** only *stages* your values, and you can stage different values on other rows as many times as you need. **Save changes** stays greyed out until something is staged, then opens the review screen.

### Dates, and the same-week rule

A date in the same week moves the entry to that day; a different week moves it to that week's timesheet. **Approved and Jira worklog entries only accept a date in the same week**: otherwise you see **A date can only be changed within the same week on this screen.** and the row is skipped.

### Billable in bulk

The **Billable** dropdown flips entries between Billable and Non-Billable, including time **approved but not yet invoiced**. The approval status is preserved, so there is no need to reject, edit and re-approve. The dropdown offers **Keep existing**, **Billable** and **Non-Billable**; Keep existing leaves the flag as it is.

![Bulk edit panel with the Billable dropdown open showing Keep existing, Billable and Non-Billable](https://klient.com/wp-content/uploads/2026/10/mass-timesheet-operations-e9-billable-dropdown-scaled.png)

The bulk edit panel's Billable dropdown: Keep existing, Billable or Non-Billable.

![Animation: selecting an Approved split, choosing Non-Billable in the bulk Billable dropdown, Apply to selected, then Confirm changes showing Billable Yes to No, closed with Back](https://klient.com/wp-content/uploads/2026/10/mass-timesheet-operations-e8-bulk-billable.webp)

Select an Approved split, choose Non-Billable, click Apply to selected, then review Billable Yes to No on the Confirm changes screen.

- Entries whose Billable value changes go on **their own timesheet detail**, so billable and non-billable time never mix on one detail. Jira worklog entries have Billable set in place.
- The review screen shows each change as a before and after line, such as **Billable: No → Yes**.
- The **Billable** column, which shows each row's current flag, appears in the Split Editor only if an administrator adds it to the Mass Timesheet Operations Fieldset.
- Reports that group by timesheet detail may show more detail lines after a bulk Billable correction.

More in the 📌 [Editable Billable Flag release notes](https://krowsoftware.my.site.com/featurehub/article?urlName=mass-timesheet-operations-editable-billable-flag-release-notes-51-11).

### Edit, move or delete?

#### Eight entries were logged on Tuesday but happened on Wednesday.

**Edit.** Set **Date** to Wednesday and leave the rest blank. If they are approved, the new date must be in the same week.

#### Two weeks of calls were logged on the wrong project.

**Move.** Use **Move to project** and **Move to task**. Hours, notes, Billable and Jira references travel with the entries.

#### Someone logged the same hour twice, with the same note.

**Delete.** Select the extra entry only, right-click and choose **Delete**, or set **Hours** to 0.

#### Approved consulting time should have been Non-Billable.

**Edit.** Set **Billable** to Non-Billable. The time stays approved.

*A real use case: Timothy finds a month of workshop time approved as Billable on a fixed-price phase. He sets Billable to Non-Billable on those rows, the time stays approved, and nobody resubmits.*

## Moving Time to Another Task or Project

The move pickers are in the same bulk edit panel. Pick a **Move to project** (optional), then a **Move to task**, then **Apply to selected** and **Save changes**. The console rebuilds the entries at the destination with their hours, notes, Billable flag and Jira references.

![Animation: moving one split to ACME - Website Redesign, then the Confirm changes screen listing the move](https://klient.com/wp-content/uploads/2026/10/mass-timesheet-operations-e10-move-time-flow.webp)

Choose the destination in the move pickers, click Apply to selected, then Save changes: the Confirm changes screen lists the move before anything is saved.

A moved split comes back as a new record with a new record number, so do not rely on the old number in notes or reports.

### Where time cannot go

The destination pickers leave out:

- archived and template projects, and projects closed for time entry
- deleted or closed tasks
- Completed tasks, when **Disable Completed Tasks** is on
- milestone tasks, when **Disable Milestone** is on

If **Task Required** is on, a project-only move is blocked with **A task is required**. Pick a destination task too.

### Assignments are handled for you

Task assignments on the destination are created where needed, and a closed one is reopened. If Only Allow Time On Booked Assignments is on, a reopened assignment that is not Booked is closed for time entry again after the move. If a resource has no Project Assignment there, the console asks about the rate (next lesson). Since 51.11 new assignments are created as a separate first step, so if the move fails they remain and a retry reuses them. See the 📌 [Moving Time to Unassigned Projects fix release notes](https://krowsoftware.my.site.com/featurehub/article?urlName=mass-timesheet-operations-moving-time-unassigned-projects-fix-release-notes-51-11).

*A real use case: two customer projects were set up for one engagement by mistake. Roxanne moves the time on the duplicate, task by task, to the project the customer signed.*

## Bill Rates When Time Moves

You cannot type a bill rate into a row: the **Bill Rate** column is read-only, because rates follow the Project Assignment. Two things change rates here: the **bill-rate prompt** when a move needs a new assignment, and **Sync Bill Rate From Current PA**.

### The bill-rate prompt

If a resource in your move has **no Project Assignment on the destination project**, a screen titled **Set a bill rate for the new assignment(s)** opens, with one card per resource and project pair.

![Set a bill rate for the new assignment(s) dialog for Roxanne Green moving to 24/7 Support Desk, with optional Bill rate, Role, Start and End date](https://klient.com/wp-content/uploads/2026/10/mass-timesheet-operations-e11-bill-rate-prompt-scaled.png)

The prompt for Roxanne Green moving time to a project where she has no assignment: Bill rate and Role are optional, with Start and End dates. Resources who already have an assignment there keep their rate and are not listed.

- **Bill rate** is optional, in the destination project's currency (nothing is converted in multi-currency orgs).
- **Role** defaults from the resource and **Start / End** from the project.
- Leave the rate blank for the **standard rate**: the rate card by role, then the resource's default rate.
- Each card shows a badge: **Rate set**, **Standard rate**, or **Invalid rate** for a negative number.
- **Create & save** creates the assignments and finishes the move; **Cancel** goes back.

If the resource *already* has an assignment on the destination, there is no prompt, as in the previous animation. A *closed* assignment is reopened without a prompt and keeps its rate.

### Which rate does moved time get?

For time moved to another project, the destination rate follows this order, the same as My Timesheets:

- 1. A rate you typed in the bill-rate prompt
- 2. The destination task's **Task Rate**
- 3. The date-effective **Assignment Rate**
- 4. The Project Assignment's bill rate, applied even when it is 0 or blank

#### The destination task has its own Task Rate and I typed nothing.

The **Task Rate** applies: nothing typed outranks it.

#### No Task Rate, but an Assignment Rate covers that date range.

The date-effective **Assignment Rate** applies.

#### No Task Rate, no Assignment Rate, and a blank assignment bill rate.

The blank or 0 assignment rate still applies. The move never invents a rate, so check the review screen.

### Sync Bill Rate From Current PA

If a rate on existing time looks wrong, fix the Project Assignment first, then select the rows and click **Sync Bill Rate From Current PA**. A **Sync Bill Rate** confirmation opens and **Bill rate synced** confirms completion. The dialog does not say so, but **invoiced rows are skipped** and keep their rate.

![Sync Bill Rate dialog over the Split Editor explaining the bill rate is synced from the destination Project Assignment](https://klient.com/wp-content/uploads/2026/10/mass-timesheet-operations-e12-sync-bill-rate-scaled.png)

The Sync Bill Rate dialog says the rate comes from the Project Assignment, that the related timesheet splits and timesheet detail are updated with the same rate, and that the action cannot be undone.

The dialog warns that the action cannot be undone, so confirm the right assignment is in place before you sync.

*A real use case: a resource's bill rate changed on the assignment last month. Timothy syncs that month's uninvoiced rows, and they now match the assignment.*

## Review, Confirm and Delete

Every commit passes a review screen first: **Save changes** opens **Confirm changes**, **Delete** opens **Confirm deletion**, and a rate sync opens **Sync Bill Rate**. Each promises **Nothing is saved until you confirm.** Six outlined areas below. Click each one.

![Confirm changes dialog listing three field edits with old and new Date and Notes, plus Back and Confirm & save](https://klient.com/wp-content/uploads/2026/10/mass-timesheet-operations-e13-confirm-changes-scaled.png)

**Confirm changes** — the title names the operation you are about to commit.

**Nothing is saved until you confirm** — closing or going back leaves every record as it was.

**Field edits** — one before and after line per change; a move shows a **Moved to** line.

**Footer summary** — splits affected, field-edited, moved and assignments to create. Compare it to your intent.

**Back** — returns to the editor so you can adjust what is staged.

**Confirm & save** — commits everything shown. This is the point of no return.

- **Confirm changes** — the title names the operation you are about to commit.
- **Nothing is saved until you confirm** — closing or going back leaves every record as it was.
- **Field edits** — one before and after line per change; a move shows a **Moved to** line.
- **Footer summary** — splits affected, field-edited, moved and assignments to create. Compare it to your intent.
- **Back** — returns to the editor so you can adjust what is staged.
- **Confirm & save** — commits everything shown. This is the point of no return.

### Read the skip counts

Entries that cannot be processed, such as invoiced time, are listed as **skipped**, never silently changed. Compare the counts to your selection and use **Back** if they do not match.

### Deleting

Choose **Delete** from the grid's right-click menu or the editor's **Bulk edit / move** menu. **Confirm deletion** states how many splits will be permanently deleted and how many skipped. Setting **Hours** to 0 with no move deletes the same way.

![Animation: right-clicking a cell, choosing Delete, the Confirm deletion screen listing three splits, then Back](https://klient.com/wp-content/uploads/2026/10/mass-timesheet-operations-e14-confirm-deletion.webp)

Right-click a cell, choose Delete, and the Confirm deletion screen lists the splits before anything is removed; Back cancels.

- Invoiced entries are skipped; approved, uninvoiced entries can be deleted.
- A timesheet emptied by a delete is cleaned up too.
- Project and assignment actuals are recomputed and utilization refreshed in the background, unless your organization has disabled that.

*A real use case: a migration loaded one week twice. Roxanne selects the duplicate block, and Confirm deletion tells her exactly how many splits will go before she commits.*

## Where Moved Time Lands, and Who Can Use This

### Moved time keeps its meaning

Two behaviours keep the data honest when entries move:

- **Status routing.** Each entry lands on a timesheet matching its own status: Approved on an Approved one, Submitted and Re-submitted on a Submitted one, Saved, Rejected and Recalled on a draft (reusing an existing draft for the same resource, week and project). A locked destination timesheet never receives moved time; a fresh one is created.
- **Same-date separation.** Entries on the same date, or with different Jira tickets, are never merged, even after a move. Two hours moved next to three existing hours stay two plus three.

### Access is one permission set, and it is broad

The **Klient Mass Timesheet Operations** permission set gates the tab and every operation. Because the console works in system context, **whoever holds it can view and act on every team's and every resource's time**, beyond their usual record access. Grant it deliberately and audit who has it.

Since 51.11 the tab ships in the Klient PSA and Klient Tab apps in Lightning, still gated by the permission set. See the 📌 [Interface Refinements release notes](https://krowsoftware.my.site.com/featurehub/article?urlName=mass-timesheet-operations-interface-refinements-release-notes-51-11).

### ⚙️ Admin only

Administrators assign the permission set. Step-by-step procedures are in the ⚙️ [Mass Timesheet Operations - Admin Guide](https://krowsoftware.my.site.com/featurehub/article?urlName=mass-timesheet-operations-admin-guide).

![Setup page for the Klient Mass Timesheet Operations permission set with its assignments](https://klient.com/wp-content/uploads/2026/10/klient-mass-timesheet-operations-permission-set.png)

The Klient Mass Timesheet Operations permission set in Setup: assigning it gives a user the tab, and reach over everyone's time.

*A real use case: a team lead asks for access to fix their own team's time. The administrator knows the set shows all teams' time, so gives it only to the one finance and delivery owner who needs it, and notes it for the next access review.*

## Best Practices

The checklist to come back to. Open each practice.

#### Narrow before you select

Filter by Project, Task, Team or Resource and group by the right period. A small grid makes a wrong selection obvious and keeps you under the 20,000-split limit.

#### Look at the Status column first

Padlocked Invoiced rows are skipped. If most of your selection is locked, the fix is not on this screen.

#### Change one thing at a time, then review

Stage a clear set of edits and read the review screen, including the footer counts, before you confirm. If the assignments to create are not zero and you did not expect it, go Back.

#### Fix the assignment, then sync

Rates follow the Project Assignment. Correct it and use Sync Bill Rate From Current PA, instead of looking for a way to type a rate.

#### Give the permission set to as few people as possible

It shows every team's time. Treat it like an admin permission and review who holds it.

*A real use case: before every month-end close, one named person runs the same routine: filter, select, check Status, stage, review, confirm. A repeatable routine keeps bulk correction from becoming a bulk mistake.*

## FAQ

The questions we hear most about fixing logged time in bulk. Click a question to see the answer.

#### Approved time is locked and I can't change the Billable flag, hours or notes. How do I fix it?

Use the **Split Editor** in Mass Timesheet Operations. Approved, not yet invoiced, time is editable there and keeps its Approved status. 📌 [How can I edit a locked approved Timesheet?](https://krowsoftware.my.site.com/featurehub/article?urlName=How-can-I-edit-a-locked-approved-Timesheet)

#### Some rows are greyed out with a padlock and my changes skipped them. How do I change invoiced time?

Not here. The article describes the supported route: uncheck the Invoice Line Item's **Include** flag, which clears the split's Invoiced flag, then unapprove and edit the timesheet. Deleting the invoice and recreating it is the safer option. 📌 [How can we delete/update invoiced timesheets?](https://krowsoftware.my.site.com/featurehub/article?urlName=How-can-we-delete-update-invoiced-timesheets)

#### I moved time to another project and it asked me to set a bill rate. What do I enter?

A rate in the destination project's currency, or blank for the standard rate. Then click **Create & save**.

#### The bill rate on a lot of my timesheets is wrong. Can I type the correct rate?

No, the Bill Rate column is read-only. Fix the Project Assignment and use **Sync Bill Rate From Current PA**. For Rate Card projects there is also a batch utility. 📌 [How can I mass update incorrect Bill Rates, on Timesheet records?](https://krowsoftware.my.site.com/featurehub/article?urlName=How-can-I-mass-update-incorrect-Bill-Rates-on-Timesheet-records)

#### I have a Non-Billable timesheet split on a Billable project. Why, and how do I fix it?

The article lists the usual causes, such as the Billable box not ticked on the task. To correct existing time, set **Billable** in the bulk edit panel. 📌 [Why do I have a Non-Billable Timesheet Split on a Billable Project?](https://krowsoftware.my.site.com/featurehub/article?urlName=Why-do-I-have-a-Non-Billable-Timesheet-Split-on-a-Billable-Project)

#### I can't see the Mass Timesheet Operations tab. Where is it?

Search the App Launcher. If it is not there, you lack the **Klient Mass Timesheet Operations** permission set: ask your administrator. The tab is Lightning only.

#### Can I approve or reject timesheets from this screen?

No. Approvals are done on the Timesheet Approval screen. This console corrects time that has already been logged.

A month of consulting time was approved as Billable, but it should have been Non-Billable. It has not been invoiced. What is the quickest correct fix?

- Reject the timesheets, edit the flag, and ask for them to be approved again
- Delete the entries and ask the consultants to log them again
- Select the entries, open Edit / Move, set Billable to Non-Billable and save
- Nothing can be done because approved time is locked

Approved, not invoiced, time is editable in the Split Editor and a Billable change keeps the approval status.

Your team logged a week of time on the wrong day. Put the steps to correct it in order.

- Select the affected cells on the grid and right-click
- Choose Edit / Move to open the Timesheet Split Editor
- Open the bulk edit panel, set Date, and click Apply to selected
- Click Save changes
- Review the confirmation screen and click Confirm & save

Selection is the scope, Apply to selected only stages, and nothing is written until Confirm & save.

You select a block of 60 entries and save. The review screen says 12 will be skipped, and those rows had padlock icons. What does that mean?

- The 12 rows were changed anyway, and the screen is only a warning
- The 12 rows are invoiced, so they are left untouched and the other 48 are processed
- The whole save is cancelled until you remove the 12 rows
- The 12 rows were moved to a draft timesheet

Invoiced rows are locked and skipped by every operation, and the rest is processed.

You move time to a project where Jenny has no Project Assignment, and you leave the rate field blank in the prompt. What rate does the new assignment use?

- Zero, because nothing was entered
- The rate from her previous project
- The standard rate: the rate card by role, then her default rate
- The move is blocked until a rate is typed

A blank rate means the standard rate. The prompt never invents one.

You move time to a task that has its own Task Rate. You typed nothing in a rate prompt. Which rate does the moved time get?

- The destination task's Task Rate
- The resource's old project rate
- The date-effective Assignment Rate, because assignments come first
- The project assignment's bill rate, even if it is higher

The order is a typed rate, the Task Rate, the date-effective Assignment Rate, then the assignment bill rate.

Which of these will the console never change for you? Select all that apply.

- Invoiced time
- Approved time that has not been invoiced
- PTO entries
- Holiday entries
- Time logged three months ago

Invoiced time is locked, and PTO and Holiday belong to the leave and holiday process. Approved, uninvoiced time is editable, and age is irrelevant.

Roxanne has a pile of submitted timesheets waiting for approval. She can approve them from the Mass Timesheet Operations grid.

- True
- False

False. Approvals are done on the Timesheet Approval screen. This console edits, moves and deletes time that has already been logged.

You give Max the Klient Mass Timesheet Operations permission set so he can fix his own team's time. What else can he now do?

- Nothing beyond his own team, because the grid follows his normal record access
- View and act on every team's and every resource's time
- Approve timesheets for his team
- Edit invoiced time on his team's projects

The console works in system context, so a holder sees and acts on all teams' time.

## Additional Resources

Every resource linked in the lessons, plus more. Have a question this course didn't answer? Ask your organization's Klient administrator, or chat with KLARA, the Klient assistant, on the [Feature Hub Support page](https://krowsoftware.my.site.com/featurehub/support).

🎓 eLearning📌 Knowledge article⚙️ Admin only

### Related courses

- 🎓 [Understanding Approval Processes - eLearning](https://krowsoftware.my.site.com/featurehub/elearning?urlName=understanding-approvals-elearning)
- 🎓 [Logging Your Time - eLearning](https://krowsoftware.my.site.com/featurehub/elearning?urlName=logging-your-time-elearning)
- 🎓 [My Timesheets - eLearning](https://krowsoftware.my.site.com/featurehub/elearning?urlName=my-timesheets-elearning)

### Guides and answers

- 📌 [Mass Timesheet Operations - Feature Reference](https://krowsoftware.my.site.com/featurehub/article?urlName=mass-timesheet-operations-feature-reference)
- 📌 [Mass Timesheet Operations - Quick Start Guide](https://krowsoftware.my.site.com/featurehub/article?urlName=mass-timesheet-operations-quick-start)
- 📌 [Mass Timesheet Operations - Feature Spotlight](https://krowsoftware.my.site.com/featurehub/article?urlName=mass-timesheet-operations-feature-spotlight)
- ⚙️ [Mass Timesheet Operations - Admin Guide](https://krowsoftware.my.site.com/featurehub/article?urlName=mass-timesheet-operations-admin-guide)
- 📌 [How can I edit a locked approved Timesheet?](https://krowsoftware.my.site.com/featurehub/article?urlName=How-can-I-edit-a-locked-approved-Timesheet)
- 📌 [How can we delete/update invoiced timesheets?](https://krowsoftware.my.site.com/featurehub/article?urlName=How-can-we-delete-update-invoiced-timesheets)
- 📌 [How can I mass update incorrect Bill Rates, on Timesheet records?](https://krowsoftware.my.site.com/featurehub/article?urlName=How-can-I-mass-update-incorrect-Bill-Rates-on-Timesheet-records)
- 📌 [Why do I have a Non-Billable Timesheet Split on a Billable Project?](https://krowsoftware.my.site.com/featurehub/article?urlName=Why-do-I-have-a-Non-Billable-Timesheet-Split-on-a-Billable-Project)

### Release notes

- 📌 [Mass Timesheet Operations - Editable Billable Flag - Release Notes - 51.11](https://krowsoftware.my.site.com/featurehub/article?urlName=mass-timesheet-operations-editable-billable-flag-release-notes-51-11)
- 📌 [Mass Timesheet Operations - Moving Time to Unassigned Projects Fix - Release Notes - 51.11](https://krowsoftware.my.site.com/featurehub/article?urlName=mass-timesheet-operations-moving-time-unassigned-projects-fix-release-notes-51-11)
- 📌 [Mass Timesheet Operations - Interface Refinements - Release Notes - 51.11](https://krowsoftware.my.site.com/featurehub/article?urlName=mass-timesheet-operations-interface-refinements-release-notes-51-11)
