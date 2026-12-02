---
title: "Mass Timesheet Operations - Quick Start Guide"
type: "Quick Start Guide"
feature: "Mass Timesheet Operations"
category: "Time & Expense"
published: "2026-07-23"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Aq29KAC"
keywords: "mass timesheet operations, bulk edit timesheets Salesforce, move timesheet entries to another project, edit approved timesheets, change billable flag on time entries, Salesforce PSA timesheet management"
---

# Mass Timesheet Operations - Quick Start Guide

> Five quick tasks to bulk-edit, move, and delete team time in Mass Timesheet Operations — from opening the grid to confirming changes.

*Quick Start Guide · [Mass Timesheet Operations](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Aq29KAC)*

---

Quick Start Guide

# Mass Timesheet Operations

Bulk-edit, move, and delete a whole team's logged time from one resource-by-date grid — in five quick tasks. Approvals are not performed here; they continue to be handled on the Timesheet Approval screen.

### In This Guide

- [1. Getting Started](#getting-started)
- [2. Basic Usage](#basic-usage)
- [3. Key Features](#key-features)
- [4. Quick Reference](#quick-reference)
- [5. Troubleshooting](#troubleshooting)

---

## 1. Getting Started

### Task 1: Open Mass Timesheet Operations and Find Your Team's Time

1. Click the **App Launcher** (grid icon) and search for **Mass Timesheet Operations**.
2. Click to open. The grid shows one row per resource and one column per date period. The **Logged** column totals each resource's hours, the **Total** footer row sums each column, and empty cells show a dot.
3. Use **Group by** to switch between **Day**, **Week**, and **Month** views, and set **Show** to control how many periods are displayed. Page backward and forward with the arrows, or click **Today** to jump back to the current period.
4. Narrow the grid with the **Project**, **Task**, **Team**, and **Resource** filters. When a Project or Task filter is active, turn on **Show only resources with logged hours** to hide empty rows.

Time off and holiday entries never appear on this grid. They belong to the leave and holiday process, so they are never edited, moved, or deleted here.

![Resource-by-date timesheet grid showing logged hours per cell, Logged totals per user, Total footer row, and a drag-selected cell range](https://klient.com/wp-content/uploads/2026/07/mass-timesheet-operations-grid-cell-selection.png)

## 2. Basic Usage

### Task 2: Select the Entries to Change

1. Click and drag across cells to select a block of entries.
2. Click or drag the resource names (row headers) or the date headers (column headers) to select whole rows or columns.
3. Click the **User** corner header to select the entire grid.
4. Hold Ctrl (Windows) or Cmd (Mac) and click to add or remove individual cells.
5. Press Esc to clear the selection.

### Task 3: Bulk-Edit in the Timesheet Split Editor

1. Right-click your selection (the menu also appears when you finish dragging) and choose **Edit / Move**. The **Timesheet Split Editor** opens, listing every timesheet entry in your selection as its own row.
2. Check the rows: invoiced entries are greyed with a lock icon and cannot be changed. Approved entries are fully editable here.
3. Select the rows you want to change (the footer shows how many are selected), then click **Bulk edit / move** and choose **Edit / Move**.
4. Fill in only what you want to change:

  - **Date**, **Notes**, **Hours** — a blank field keeps the existing value; setting **Hours** to 0 deletes the entries.
  - **Billable** — choose **Keep existing**, **Billable**, or **Non-Billable**.
  - **Jira Issue Key** and **Jira Summary** — update ticket references if you use them.

5. Click **Apply to selected**. The changes are staged in the editor — nothing is saved yet.
6. Click **Save changes**, review the confirmation screen, then click **Confirm & save**.

When an entry's Billable value changes, it is placed on its own timesheet detail so billable and non-billable time never mix — and its approval status is preserved.

![Timesheet Split Editor modal listing timesheet splits with the bulk edit panel open: Date, Notes, Hours, Billable, Jira fields and move-to-task picker](https://klient.com/wp-content/uploads/2026/07/timesheet-split-editor-bulk-edit-billable.png)

### Task 4: Move Time to Another Task or Project

1. Select entries and open the bulk edit panel (see Task 3, steps 1-3).
2. Pick a destination with **Move to project (optional — narrows the task list)** and **Move to task (type to search)**. Only valid destinations appear — archived projects, projects closed for time entry, and (depending on your organization's settings) completed tasks and milestones are excluded.
3. Click **Apply to selected**, then **Save changes**.
4. If a resource has no assignment on the destination project, the **Set a bill rate for the new assignment(s)** prompt appears. Enter a rate in the destination project's currency — or leave it blank to use the standard rate — adjust the role and dates if needed, and click **Create & save**.
5. Review the confirmation screen and click **Confirm & save**. Moved time keeps its approval status and lands on a timesheet that matches it.

### Task 5: Delete Entries and Confirm

1. Select the entries, then choose **Delete** from the right-click menu on the grid — or, inside the **Timesheet Split Editor**, click **Bulk edit / move** and choose **Delete**.
2. Review the confirmation screen. Every operation — edit, move, or delete — ends here: it lists each entry's old and new values (for example, "Billable: No → Yes") and how many invoiced entries will be skipped. Nothing is saved until you confirm.
3. Click **Confirm & save** to commit, or **Back** to adjust your changes.

Invoiced entries are never deleted — they are skipped automatically and reported in the result.

## 3. Key Features

#### Approved Time Is Editable

Edit, move, or delete approved (not yet invoiced) entries directly — the approval status is preserved throughout.

#### Invoiced Time Is Protected

Invoiced (billed) entries appear greyed with a lock icon and are skipped by every bulk operation.

#### Blank Means Keep

In the bulk edit panel, only the fields you fill in are applied. Setting Hours to 0 deletes the entries.

#### Nothing Saves Without Confirmation

Every edit, move, and delete is reviewed on a confirmation screen before anything is committed.

## 4. Quick Reference

| Action | How |
| --- | --- |
| Open the grid | **App Launcher → Mass Timesheet Operations** |
| Change the view | **Group by: Day / Week / Month**, then set **Show** |
| Jump to the current period | Click **Today** |
| Select a block of entries | Click and drag across cells |
| Select a full row or column | Click the resource name or the date header |
| Select everything | Click the **User** corner header |
| Add or remove single cells | Press Ctrl/Cmd and click |
| Clear the selection | Press Esc |
| Edit or move entries | Right-click → **Edit / Move** |
| Delete entries | Right-click → **Delete** (or set **Hours** to 0) |
| Commit your changes | **Save changes → Confirm & save** |

## 5. Troubleshooting

### Common Issues

#### Issue: You can't find the Mass Timesheet Operations tab

**Cause:** Access to the tab and its operations is granted through a permission set.

**Solution:**

1. Ask your administrator for the **Klient Mass Timesheet Operations** permission set.
2. Once it is assigned, open the **App Launcher** and search for **Mass Timesheet Operations** again.

#### Issue: Rows in the editor are greyed with a lock icon

**Cause:** Those entries are invoiced (billed), and invoiced time is protected everywhere on this screen.

**Solution:**

1. No action is needed — invoiced rows are excluded from bulk edits, moves, and deletes automatically, and the confirmation screen reports how many were skipped.

#### Issue: "Too much data to load" message

**Cause:** The grid loads up to 20,000 timesheet entries at a time.

**Solution:**

1. Narrow the results with the **Project**, **Task**, **Team**, or **Resource** filters.
2. Reduce the **Show** period count or switch **Group by** to a shorter view.
