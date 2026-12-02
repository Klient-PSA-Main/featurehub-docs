---
title: "Mass Timesheet Operations - Feature Reference"
type: "Feature Reference"
feature: "Mass Timesheet Operations"
category: "Time & Expense"
published: "2026-10-14"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Aq5NKAS"
keywords: "mass timesheet operations, bulk edit timesheets Salesforce, move timesheet entries to another project, edit approved timesheets, change billable flag on time entries, Salesforce PSA timesheet management"
---

# Mass Timesheet Operations - Feature Reference

> Comprehensive reference for Mass Timesheet Operations: grid, Split Editor, Billable editing, moves, rate precedence, delete rollups, rules, and configuration.

*Feature Reference · [Mass Timesheet Operations](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Aq5NKAS)*

---

Feature Reference

# Mass Timesheet Operations

Comprehensive documentation for all Mass Timesheet Operations capabilities in Klient PSA — the bulk console for editing, moving, and deleting a whole team's logged time from a single resource-by-date grid.

#### Mass Timesheet Operations vs. Mass Timesheet Approval

These are two different screens with two different jobs. **Mass Timesheet Operations** (this feature) is the bulk editing console: edit, move, and delete logged time across an entire team. **Mass Timesheet Approval** (the **Timesheet Approval** tab) is where approvers approve or reject submitted time. Approvals are never performed on the operations grid — approvals continue to be handled in your existing approval screen. For the approval workflow, see the Timesheet Approval documentation.

The Operations Grid

[1.1 Resource-by-Date Grid](#feature-1-1) [1.2 Day / Week / Month Views](#feature-1-2) [1.3 Filters](#feature-1-3) [1.4 Selecting Entries](#feature-1-4) [1.5 Context Menu](#feature-1-5)

Timesheet Split Editor

[2.1 Split Editor Overview](#feature-2-1) [2.2 Bulk Editing Fields](#feature-2-2) [2.3 Editing the Billable Flag](#feature-2-3) [2.4 Moving Time to Another Task or Project](#feature-2-4) [2.5 Cross-Project Moves and the Bill-Rate Prompt](#feature-2-5) [2.6 Sync Bill Rate and Rate Precedence](#feature-2-6) [2.7 Confirmation Screen](#feature-2-7) [2.8 Deleting Entries](#feature-2-8)

Rules & Data Integrity

[3.1 Protection Rules](#feature-3-1) [3.2 Status Routing & Same-Date Separation](#feature-3-2)

Configuration & Access

[4.1 Permission Set & Tab Access](#feature-4-1) [4.2 Split Editor Columns (Field Set)](#feature-4-2) [4.3 Behavior Settings](#feature-4-3)

---

## 1. The Operations Grid

### 1.1 Resource-by-Date Grid

A grid of people and dates that lays out every resource's logged hours in one place.

#### What it does

Displays your team's logged time as a grid: one row per resource, one column per date period, with the hours logged in each cell. A **Logged** column totals each resource's row, and a **Total** footer row totals each column.

#### Who it's for

Resource managers, project managers, and PSA administrators who maintain logged time for a whole team.

#### Why use it

See everyone's time at a glance and act on any block of it — without opening timesheets one at a time.

![Resource-by-date timesheet grid showing logged hours per cell, Logged totals per user, Total footer row, and a drag-selected cell range](https://klient.com/wp-content/uploads/2026/07/mass-timesheet-operations-grid-cell-selection.png)

#### How to Use It

1. Open the **App Launcher** and search for **Mass Timesheet Operations**.
2. The grid loads with each resource on its own row. Each cell shows the hours that resource logged in that date period; cells with no logged time show a dot.
3. Read the **Logged** column for each resource's total across the loaded period, and the **Total** footer row for each date column's total.
4. The corner header is labeled **User** — clicking it selects the entire grid (see 1.4).
5. If no resources match the current filters, the grid shows **No resources found.**

#### Tips

- The grid loads up to **20,000 timesheet splits** at a time. If the current view would exceed that, a **Too much data to load** message appears — narrow by **Project**, **Task** or **Resource**, or shorten the visible period.
- The rows list resources (Project Resources) matching your current filters, so combining filters (see 1.3) keeps the grid focused and fast.

### 1.2 Day / Week / Month Views

Flexible time-axis controls: group the columns by day, week, or month, choose how many periods to show, and page through time.

#### What it does

The **Group by** buttons switch the date columns between **Day**, **Week**, and **Month**. The **Show** input controls how many periods are visible, and paging arrows move backward and forward in time.

#### Who it's for

Anyone reviewing time at different zoom levels — daily detail for corrections, monthly overview for cleanup projects.

#### Why use it

Match the grid to the size of the job: a single week's fix or a quarter-long migration cleanup.

#### How to Use It

1. Click **Day**, **Week**, or **Month** next to **Group by** to change the column granularity.
2. Set **Show** to the number of periods you want visible. Defaults are **7** days, **8** weeks, or **6** months; you can show up to **365** days, **52** weeks, or **12** months.
3. Use the previous / next arrows to page through time, period by period.
4. Click **Today** to jump back to the current period. The view centers around today, matching the Resource Planner.
5. Click the start date in the top bar to pick a specific start date from a calendar.

#### Tips

- Larger windows load more timesheet splits — if you hit the 20,000-split cap, reduce **Show** or add filters.

### 1.3 Filters

Searchable multi-select filters for Project, Task, Team, and Resource, plus a toggle to hide resources with no logged hours.

#### What it does

Narrows the grid to exactly the time you need to work on. Each filter is a searchable multi-select showing **All projects**, **All tasks**, **All teams**, or **All resources** until you pick values.

#### Who it's for

Managers working on one project's cleanup, one team's week, or one resource's history.

#### Why use it

Filters keep the grid readable and keep large orgs under the 20,000-split load cap.

#### How to Use It

1. Click a filter (**Project**, **Task**, **Team**, or **Resource**) and type to search; select one or more values. Selected values appear as removable chips.
2. Combine filters — for example one project plus one team — to focus the grid.
3. Click **Clear all** to remove the selected values from a filter.
4. Switch on **Show only resources with logged hours** to hide resources with empty rows.

#### Tips

- The **Show only resources with logged hours** toggle is only visible while a **Project** or **Task** filter is active. It switches on automatically when you set a Project or Task filter with no Team or Resource filter.

### 1.4 Selecting Entries

Fast, spreadsheet-style selection: drag cells, click headers, select everything, or fine-tune with Ctrl/Cmd-click.

#### What it does

Lets you pick any block of logged time — a few cells, a whole person, a whole day, or the entire grid — as the input to an edit, move, or delete.

#### Who it's for

Anyone performing a bulk operation — selection defines exactly which entries the operation touches.

#### Why use it

The selection is the scope: one drag can replace dozens of individual timesheet visits.

#### How to Use It

1. Click and drag across cells to select a rectangular block of entries.
2. Click or drag row headers to select entire resources, or column headers to select entire date columns.
3. Click the corner **User** header to select the entire grid.
4. Hold **Ctrl** (Windows) or **Cmd** (Mac) and click to add or remove individual cells from the selection.
5. Press **Esc** to clear the selection.

### 1.5 Context Menu

Right-click a selection to act on it: Edit / Move or Delete.

#### What it does

Opens a menu on the current selection with two actions: **Edit / Move** (opens the Timesheet Split Editor) and **Delete**.

#### Who it's for

Anyone who has made a selection and is ready to act on it.

#### Why use it

One gesture takes you from "these entries" to "do this to them".

#### How to Use It

1. Select entries on the grid (the menu also appears after a drag selection).
2. The menu header summarizes the selection — for example **2 users × 5 cols · 10 cells**.
3. Choose **Edit / Move** to open the Timesheet Split Editor (Section 2), or **Delete** to remove the selected entries (see 2.8 — a confirmation screen always follows).

## 2. Timesheet Split Editor

### 2.1 Split Editor Overview

The editing workspace: every selected entry as its own row, with staging, review, and save in one place.

#### What it does

The **Timesheet Split Editor** lists each selected entry as one row — one row per Timesheet Split (`Krow__Timesheet_Split__c`) record, ordered by user and date. From here you bulk-edit fields, move time to other tasks or projects, sync bill rates, or delete.

#### Who it's for

Managers and admins making the actual changes after selecting entries on the grid.

#### Why use it

Edit dates, descriptions, hours, and more across many entries at the same time — with a review step before anything is saved.

![Timesheet Split Editor modal listing timesheet splits with the bulk edit panel open: Date, Notes, Hours, Billable, Jira fields and move-to-task picker](https://klient.com/wp-content/uploads/2026/07/timesheet-split-editor-bulk-edit-billable.png)

#### How to Use It

1. Select entries on the grid and choose **Edit / Move** from the context menu.
2. Review the rows. Columns come from an admin-configurable field set (see 4.2) — drag column headers to reorder, click them to sort, and drag their edges to resize.
3. Rows shown greyed with a lock icon are **Invoiced** — invoiced time cannot be edited. Rows with **Approved** status remain fully editable here.
4. Select rows to work on — the footer shows how many of the loaded timesheet splits are selected.
5. Use the footer buttons: **Sync Bill Rate From Current PA** (see 2.6), **Bulk edit / move** (opens a menu with **Edit / Move** and **Delete**), and **Save changes**.

#### Tips

- **Save changes** stays disabled until at least one change has been staged — you can never accidentally save an empty edit.
- The **Bill Rate** column is read-only: it comes from the resource's Project Assignment. Use **Sync Bill Rate From Current PA** to refresh it (see 2.6).

### 2.2 Bulk Editing Fields

Change Date, Notes, Hours, Billable, and Jira references across many entries at once — blank fields keep their current values.

#### What it does

The bulk edit panel applies one set of values to every selected row. Its title says it all: **Bulk edit N row(s) — leave a field blank to keep it unchanged**.

#### Who it's for

Anyone correcting the same mistake across many entries — wrong descriptions, wrong day, wrong hours.

#### Why use it

Fix ten, fifty, or five hundred entries with one panel instead of one at a time.

#### How to Use It

1. In the Split Editor, select the rows to change and open the bulk edit panel via **Bulk edit / move** > **Edit / Move**.
2. Fill in only the fields you want to change: **Date**, **Notes**, **Hours** (quarter-hour steps, minimum 0), **Billable** (see 2.3), **Jira Issue Key** (up to 25 characters), and **Jira Summary** (up to 255 characters). Fields left blank keep each row's existing value.
3. Click **Apply to selected**. This stages the changes on the selected rows — nothing is saved yet. Repeat with other selections and values as needed.
4. Click **Save changes** to review everything on the confirmation screen (see 2.7), or **Cancel** to close the panel without staging.

#### Tips

- Setting **Hours** to **0** (with no move) deletes the entry when you save — a quick way to zero out mistaken time.
- Date changes within the same week move the entry to the new day. A date in a different week moves the entry to that week's timesheet. Approved entries and Jira worklog entries only accept dates within the same week — for those, a different-week date shows **A date can only be changed within the same week on this screen.** and the row is skipped.

### 2.3 Editing the Billable Flag

Flip entries between Billable and Non-Billable in bulk — including approved (not yet invoiced) time — without breaking approval status.

#### What it does

The **Billable** dropdown in the bulk edit panel offers **Keep existing**, **Billable**, and **Non-Billable**. Entries whose Billable value changes are placed on their own timesheet detail so billable and non-billable time never mix on one detail.

#### Who it's for

Finance and delivery managers correcting the Billable flag before invoicing — especially on time that is already approved.

#### Why use it

Removes the reject → edit → re-approve workaround: approved entries keep their **Approved** status through a Billable change.

#### How to Use It

1. Select the rows to change and open the bulk edit panel.
2. Set **Billable** to **Billable** or **Non-Billable** (or leave **Keep existing** to make no change). The panel's help text explains: "Change the Billable flag on the selected splits. Splits whose Billable changes are moved onto their own Timesheet Detail."
3. Click **Apply to selected**, then **Save changes**. The confirmation screen shows each change as a before/after line, for example **Billable: No → Yes**.

#### Tips

- Approved entries keep their **Approved** status through the change, and the original approved entry is removed as part of the isolation so hours are never counted twice.
- Entries that came in as Jira worklogs (with no timesheet detail behind them) have their Billable value set directly in place — no isolation needed.
- The read-only **Billable** column showing each row's current value only appears if your administrator has added it to the Split Editor field set (see 4.2). The bulk-edit **Billable** dropdown works either way.
- Because each Billable change creates a separate timesheet detail, reports that group by timesheet detail may show more detail lines after a bulk Billable correction.

### 2.4 Moving Time to Another Task or Project

Re-task logged time in bulk: pick a destination project and task, and the console rebuilds the entries there.

#### What it does

The bulk edit panel's move pickers — **Move to project (optional — narrows the task list)** and **Move to task (type to search)** — send the selected entries to a different task or project, carrying hours, notes, Billable flag, and Jira references with them.

#### Who it's for

Managers fixing time logged on the wrong project, duplicate projects, or the wrong task.

#### Why use it

Replaces the log-in-as-user, recall, re-log, resubmit routine with a single bulk operation.

#### How to Use It

1. Select the rows to move and open the bulk edit panel.
2. Optionally pick a project in **Move to project** — this narrows the task list to that project's tasks.
3. Type in **Move to task** to search for the destination task, or leave it on **Keep current task**.
4. Click **Apply to selected**, then **Save changes** and confirm. Task assignments on the destination are created automatically where needed; a destination task assignment that was closed for time entry is reopened automatically.

#### Tips

- Destination pickers exclude places time cannot go: archived and template projects, closed projects, projects closed for time entry, and deleted or closed tasks. Completed tasks are hidden when the **Disable Completed Tasks** setting is on, and milestone tasks are hidden when **Disable Milestone** is on (see 4.3).
- If your org requires a task on every timesheet (the **Task Required** setting), a project-only move is blocked with the message **A task is required** — pick a destination task as well.
- Moving time to a project where the resource has no assignment triggers the bill-rate prompt — see 2.5.

### 2.5 Cross-Project Moves and the Bill-Rate Prompt

When a move needs a project assignment that doesn't exist yet, a prompt lets you create it — rate, role, and dates — before the move completes.

#### What it does

If any resource in the move has no Project Assignment on the destination project, the **Set a bill rate for the new assignment(s)** screen appears with one card per resource-and-project pair, so the new assignments are created with the right rate.

#### Who it's for

Managers moving time across projects — including projects the resource was never staffed on.

#### Why use it

The move never silently invents a rate: you either set one or knowingly accept the standard rate.

#### How to Use It

1. Stage a move to a project where a resource has no assignment, then click **Save changes**. The prompt opens with a card for each resource → destination project pair.
2. Enter the **Bill rate** (optional) in the destination project's currency. In multi-currency orgs there is no automatic conversion — you enter the rate in the destination currency.
3. Optionally adjust the **Role** (defaults from the resource) and the **Start** / **End** dates (default from the project's dates).
4. Leave the rate blank to use the standard rate — derived from the rate card by role, then from the resource's default rate, converted to the destination currency. Each card shows a badge: **Rate set**, **Standard rate**, or **Invalid rate**.
5. Click **Create & save** to create the assignment(s) and complete the move, or **Cancel** to go back.

#### Tips

- Negative rates are rejected — the card shows the **Invalid rate** badge and an error until corrected.
- If the resource has a closed assignment on the destination project, it is reopened automatically and keeps its existing rate — no prompt appears.
- Very large multi-week moves to projects where resources have no assignments can hit platform processing limits — move in smaller batches if you see an error.

### 2.6 Sync Bill Rate and Rate Precedence

Bill rates are never typed into rows directly — they follow the project assignment, with a sync action and a predictable precedence for moves.

#### What it does

**Sync Bill Rate From Current PA** re-pulls the rate from each resource's Project Assignment on the entry's current project and applies it across the related timesheet detail. For moved time, a four-step precedence decides the destination rate.

#### Who it's for

Finance teams and managers keeping bill rates consistent with project assignments after corrections.

#### Why use it

Rates stay auditable: they always trace back to an assignment, a task rate, or a rate you explicitly set.

#### How to Use It

1. In the Split Editor, select the rows to refresh and click **Sync Bill Rate From Current PA**.
2. Review the **Sync Bill Rate** confirmation screen, then confirm. A **Bill rate synced** message confirms completion. Invoiced entries are skipped.

#### Tips

- When time moves to another project, the destination rate follows this precedence, matching My Timesheets:

  1. A rate you typed in the bill-rate prompt (see 2.5)
  2. The destination task's rate — Task Rate (`Krow__Task_Rate__c`)
  3. The date-effective assignment rate — Assignment Rate (`Krow__Assignment_Rate__c`)
  4. The project assignment's bill rate — applied even when it is 0 or blank

- The **Bill Rate** column in the editor is read-only by design; the sync action and the precedence above are the two ways rates change here.

### 2.7 Confirmation Screen

Every commit — edit, move, delete, or rate sync — passes through a full review screen before anything is written.

#### What it does

Shows exactly what is about to happen: summary pills for changes, moves, field edits, deletions, and rate syncs; a per-entry before/after diff for every changed field; and counts of entries that will be skipped.

#### Who it's for

Everyone — the review step is mandatory for every operation on this screen.

#### Why use it

Bulk operations are safe because nothing is committed sight-unseen: "Nothing is saved until you confirm."

#### How to Use It

1. Click **Save changes** (or confirm a delete or rate sync). The screen opens titled **Confirm changes**, **Confirm deletion**, or **Sync Bill Rate** depending on the operation, with the subtitle "Review everything below before it is committed. Nothing is saved until you confirm."
2. Review each entry's before → after lines — for example **Billable: No → Yes**, a new **Date**, changed **Hours**, or a **Moved to** line naming the destination.
3. Check the skip counts — entries that cannot be processed (such as invoiced time) are listed as skipped rather than silently changed.
4. Read the footer summary of affected entries, field edits, moves, and assignments to create.
5. Click **Confirm & save** to commit, or **Back** to return to the editor and adjust.

### 2.8 Deleting Entries

Bulk-delete logged time with full financial cleanup: actuals and utilization are recomputed after every delete.

#### What it does

Permanently deletes the selected timesheet splits after confirmation. Invoiced entries are skipped automatically; approved (not invoiced) entries can be deleted.

#### Who it's for

Admins and managers cleaning up duplicate, migrated, or mistaken time.

#### Why use it

Deletes keep the books straight: project and assignment actuals are recomputed, and resource utilization refreshes in the background.

#### How to Use It

1. Choose **Delete** from the grid's context menu, or from the Split Editor's **Bulk edit / move** menu.
2. Review the **Confirm deletion** screen — it states how many timesheet split(s) will be permanently deleted and how many will be skipped.
3. Click **Confirm & save**. The result message reports the count deleted and the count skipped (invoiced or otherwise finalized).

#### Tips

- If a deletion empties a timesheet, the empty timesheet is cleaned up as well — no hollow records left behind.
- Setting **Hours** to **0** in the bulk edit panel (with no move) is an equivalent way to delete entries.
- After deletion, project and assignment actuals are recomputed and resource utilization is refreshed in the background (unless your org disables these recomputes — see 4.3).

## 3. Rules & Data Integrity

### 3.1 Protection Rules

Three simple rules decide what the console can and cannot touch: invoiced time is locked, PTO/Holiday time is excluded, approved time is editable.

#### What it does

Enforces hard boundaries on every operation so bulk actions can never corrupt billed or leave-managed time.

#### Who it's for

Everyone using the console — and finance teams relying on invoiced data staying immutable.

#### Why use it

You can operate at bulk speed with confidence: the rules are enforced automatically on every edit, move, delete, and sync.

#### How It Works

| Time state | Behavior on this screen |
| --- | --- |
| **Invoiced** | Locked everywhere. Rows appear greyed with a lock icon ("Invoiced time cannot be edited") and are skipped by every edit, move, delete, and bill-rate sync. |
| **PTO / Holiday** | Never appears on the grid or in the Split Editor. Time off and holiday records are owned by the leave and holiday process, so this console never edits, moves, or deletes them. |
| **Approved (not invoiced)** | Fully editable, movable, and deletable here. Approval status is preserved through edits such as Billable changes. |

#### Tips

- Approvals themselves are out of scope: approvals continue to be handled in your existing approval screen.

### 3.2 Status Routing & Same-Date Separation

Moved time always lands on a timesheet that matches its approval status, and entries edited together that land on the same date are kept apart.

#### What it does

When entries move, the console routes each one to a destination timesheet whose approval status matches the entry's own status — and keeps same-date entries edited together on separate lines.

#### Who it's for

Approvers and admins who need moved time to keep its audit meaning, and Jira-integrated teams whose worklog references must survive moves.

#### Why use it

Approved time stays approved, submitted time stays submitted, and entries edited together on the same date keep their own Jira ticket reference and note.

#### How It Works

- **Status routing:** an **Approved** entry lands on an Approved timesheet on the destination; a **Submitted** or **Re-submitted** entry lands on a Submitted timesheet; a **Saved**, **Rejected**, or **Recalled** entry lands on a saved (draft) timesheet — reusing an existing draft for the same resource, week, and project when one exists.
- **No mixing into locked sheets:** a destination timesheet in a locked state never receives moved time — a fresh timesheet with the matching status is created instead.
- **Same-date separation:** when two or more entries you edit or move in the same save land on the same task, week, status and date, each gets its own timesheet and timesheet detail, so their Jira ticket references, daily notes and hours stay distinct.
- **Adding to a draft:** saved, rejected or recalled time moved onto an existing draft timesheet is added to the matching timesheet detail. If that detail already has hours on the same day, the hours are added together, and the moved entry's note, if it has one, replaces that day's note.

## 4. Configuration & Access

This section summarizes the admin surface. For step-by-step setup procedures, see the Mass Timesheet Operations Admin Guide.

### 4.1 Permission Set & Tab Access

One permission set gates the whole feature — and grants system-wide reach over timesheet data.

#### What it does

The **Klient Mass Timesheet Operations** (`Krow__Mass_Timesheet_Approvals`) permission set gates both the **Mass Timesheet Operations** tab and every operation on it.

#### Who it's for

Administrators deciding who may bulk-edit the organization's logged time.

#### Why use it

A single, auditable assignment controls access to a powerful console.

#### Key Facts

- Assign via **Setup > Permission Sets > Klient Mass Timesheet Operations > Manage Assignments**. Full procedure in the Admin Guide.
- The **Mass Timesheet Operations** tab is included in the **Klient PSA** and **Klient Tab** apps and is available from the **App Launcher**; administrators can also add it to other Lightning apps.
- **System-context access:** the console operates in system context, so permission set holders can view and act on all teams' and all resources' logged time — beyond their usual record-level access. Audit who holds this permission set.
- Users without the permission set do not see the tab and cannot perform any operation.

### 4.2 Split Editor Columns (Field Set)

A field set controls which columns the Timesheet Split Editor displays — including whether the Billable column appears.

#### What it does

The **Mass Timesheet Operations Fieldset** (`Krow__Mass_Timesheet_Operations_Fieldset`) field set on Timesheet Split (`Krow__Timesheet_Split__c`) drives the Split Editor's columns.

#### Who it's for

Administrators tailoring which entry fields their users see while editing.

#### Why use it

Show your org exactly the columns it needs — for example, add Billable so users can see each entry's current flag.

#### Default Columns (8)

| Column | Field (API name) | Notes |
| --- | --- | --- |
| Notes | `Krow__Time_Comments__c` | Editable via bulk edit |
| Date | `Krow__Date__c` | Editable via bulk edit |
| Hours | `Krow__Hours__c` | Editable via bulk edit; 0 deletes |
| Task | `Krow__Krow_Task__c` | Shows where the time comes from, with a badge when a move is staged |
| Resource | `Krow__Project_Resource__c` | Read-only |
| Status | `Krow__Approval_Status__c` | Read-only status badge |
| Bill Rate | `Krow__Bill_Rate_New__c` | Read-only; from the Project Assignment |
| Amount | `Krow__Bill_Amount__c` | Read-only; rate × hours |

#### Key Facts

- **Billable** (`Krow__Billable__c`) is not displayed by default. Add it to the field set at **Setup > Object Manager > Timesheet Split > Field Sets > Mass Timesheet Operations Fieldset** to show a read-only Billable column. The bulk-edit **Billable** dropdown works whether or not the column is displayed.
- Fields an administrator adds to the field set render read-only; lookup fields are clickable links.
- Column configuration procedures are covered in the Admin Guide.

### 4.3 Behavior Settings

Existing org settings shape what users can do on this screen — no settings are exclusive to it.

#### What it does

Standard Klient configuration settings determine move rules, week alignment, destination task visibility, and whether financial recomputes run.

#### Who it's for

Administrators reviewing how their existing configuration plays out on the operations console.

#### Why use it

The console honors the same rules as My Timesheets, so behavior stays consistent across the product.

#### Settings That Shape This Screen

| Setting (API name) | Effect here |
| --- | --- |
| Task Required (`Krow__Krow_Timesheet_Configuration__c.Krow__Task_Required__c`) | Blocks project-only moves; users see the **A task is required** message and must pick a destination task. |
| Disable Completed Tasks (`Krow__Krow_Timesheet_Configuration__c.Krow__Disable_Completed_Tasks__c`) | Hides Completed tasks from the destination-task search. |
| Disable Milestone (`Krow__Krow_Timesheet_Configuration__c.Krow__Disable_Milestone__c`) | Hides milestone tasks from the destination-task search. |
| Week Start Day (`Krow__Krow_Configuration__c.Krow__Week_Start_Day__c`) | Aligns the grid's weeks and the destination weeks for moves (default Monday). |
| Enable Timesheet Split By Month (`Krow__Krow_Configuration__c.Krow__Enable_Timesheet_Split_By_Month__c`) | Aligns destination periods to month boundaries on cross-week moves. |
| Disable Timesheet Rollups (`Krow__Trigger_Settings__c.Krow__Disable_Timesheet_Rollups__c`) | Skips the project and assignment actuals recompute after saves and deletes. |
| Disable Resource Utilization (`Krow__Trigger_Settings__c.Krow__Disable_Resource_Utilization__c`) | Skips the resource utilization recompute after saves and deletes. |

#### Tips

- These settings are org-wide — changing them affects My Timesheets and other timesheet surfaces too, not only this console. See the Admin Guide for review procedures.

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Resource-by-Date Grid | The Operations Grid | See every resource's logged hours as a grid of people and dates |
| 1.2 | Day / Week / Month Views | The Operations Grid | Zoom the grid from daily detail to a 12-month overview |
| 1.3 | Filters | The Operations Grid | Narrow the grid by Project, Task, Team, or Resource |
| 1.4 | Selecting Entries | The Operations Grid | Drag, header-click, or Ctrl/Cmd-click to define the operation's scope |
| 1.5 | Context Menu | The Operations Grid | Launch Edit / Move or Delete on the current selection |
| 2.1 | Split Editor Overview | Timesheet Split Editor | Work each selected entry as a row with configurable columns |
| 2.2 | Bulk Editing Fields | Timesheet Split Editor | Change Date, Notes, Hours, and Jira references across many entries |
| 2.3 | Editing the Billable Flag | Timesheet Split Editor | Flip Billable / Non-Billable in bulk, even on approved time |
| 2.4 | Moving Time to Another Task or Project | Timesheet Split Editor | Re-task logged time to the right project and task |
| 2.5 | Cross-Project Moves and the Bill-Rate Prompt | Timesheet Split Editor | Create missing assignments with the right rate during a move |
| 2.6 | Sync Bill Rate and Rate Precedence | Timesheet Split Editor | Refresh rates from project assignments; predictable move rates |
| 2.7 | Confirmation Screen | Timesheet Split Editor | Review every before/after change before anything is saved |
| 2.8 | Deleting Entries | Timesheet Split Editor | Bulk-delete with actuals and utilization recomputed |
| 3.1 | Protection Rules | Rules & Data Integrity | Invoiced locked, PTO/Holiday excluded, approved editable |
| 3.2 | Status Routing & Same-Date Separation | Rules & Data Integrity | Moves preserve approval status and keep same-date entries edited together apart |
| 4.1 | Permission Set & Tab Access | Configuration & Access | Gate the console with one permission set (system-context access) |
| 4.2 | Split Editor Columns (Field Set) | Configuration & Access | Choose the editor's columns; add Billable to display it |
| 4.3 | Behavior Settings | Configuration & Access | Org settings that shape moves, weeks, and recomputes |

**Total Features: 18**
