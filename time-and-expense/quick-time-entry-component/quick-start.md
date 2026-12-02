---
title: "Quick Time Entry Component - Quick Start Guide"
type: "Quick Start Guide"
feature: "Quick Time Entry Component"
category: "Time & Expense"
published: "2026-11-03"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009PVRKA2"
keywords: "quick time entry, getting started, time tracking, timer, log time, Salesforce PSA"
---

# Quick Time Entry Component - Quick Start Guide

> Get started with Quick Time Entry in Klient PSA. Learn to log time, use the built-in timer, and review entries from the Task Side Panel.

*Quick Start Guide · [Quick Time Entry Component](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009PVRKA2)*

---

Quick Start Guide

# Quick Time Entry Component

Learn how to log project time, use the built-in timer, and review entries from the Task Side Panel.

### In This Guide

- [1. Getting Started](#getting-started)
- [2. Log Time with Quick Time Entry](#log-time)
- [3. Use the Built-in Timer](#timer)
- [4. Review Time on a Task](#review)
- [5. Log Time from the Task Side Panel](#side-panel)
- [6. Review and Submit Your Timesheet](#submit)
- [7. Key Features](#key-features)
- [8. Quick Reference](#quick-reference)
- [9. Troubleshooting](#troubleshooting)

---

## 1. Getting Started

Quick Time Entry is available in several locations throughout Klient PSA:

- **Klient Home Page** — Available out of the box. From the **App Launcher**, open **Klient PSA**, and the Quick Time Entry widget appears on the Home page.
- **Utility Bar** — If your admin has added it to the app's utility bar, look for the **Quick Time Entry** icon at the bottom of the screen.
- **Global Action** — If your admin has added the **Quick Time Entry** action to the Global Publisher Layout, click the **+** icon in the global actions bar.

## 2. Log Time with Quick Time Entry

1. Open the **Quick Time Entry** widget from any access point above.
2. (Optional) Use the built-in **Timer** at the top to track time live — it auto-fills **Hours** when stopped.
3. **Account** — if shown, select an Account. Picking one filters the Project list. Your admin can mark this required.
4. **Project** — required. Select from the dropdown or search.
5. **Milestone** — if shown, select from the dropdown or search. May be required.
6. **Task** — if shown, select from the dropdown or search.
7. **Role** — if shown, select from search. Optional.
8. **Billable** — if shown, check the box (may be read-only depending on the project/task).
9. **Hours** — required. Supports `1.5`, `1,5`, or `1:30` formats.
10. **Date** — pick the work date.
11. **Notes** — if shown, add a description.
12. Fill in any additional custom fields your admin has added.
13. Click **Save** (or **Reset** to clear the form).

![Klient PSA Quick Time Entry widget showing Account, Project, Task, Role, Billable, Hours, Date, Notes and Milestone fields with the built-in timer](https://klient.com/wp-content/uploads/2026/07/quick-time-entry-widget-all-fields.png)

## 3. Use the Built-in Timer

1. Open **Quick Time Entry** and select your **Project** and **Task** first (required for the timer).
2. Click the **Play** button to start the timer.
3. The timer displays elapsed time in **HH:MM:SS** format.
4. Click **Pause** to temporarily stop (click again to resume).
5. Click **Stop** when finished — the elapsed time automatically fills the **Hours** field.
6. Review the hours and click **Save**.

**Pro tip:** The timer state persists even if you navigate to other pages. You can start a timer, work across different Salesforce pages, and come back to stop it.

![Quick Time Entry timer active showing elapsed time in HH:MM:SS format with Play, Pause, and Stop buttons](https://klient.com/wp-content/uploads/2026/07/quick-time-entry-timer-running.png)

## 4. Review Time on a Task

1. Open a task in the **Task Side Panel** from **Project Workspace**, **Kanban**, or **Resource Planner**.
2. Click the **Time** tab.
3. Review the time entry table showing **Date**, **Resource**, **Role**, **Hours**, and **Notes**.
4. Click column headers to sort entries.
5. Check the **Task Summary: Scheduled vs Logged** section at the bottom:

  - **By Resource** table shows each team member's scheduled vs logged hours.
  - **By Role** table shows hours grouped by project role.

![Task Side Panel with Time tab selected displaying time entry table and task summary with By Resource and By Role breakdowns](https://klient.com/wp-content/uploads/2026/07/quick-time-entry-task-side-panel-time-tab-scaled.png)

## 5. Log Time from the Task Side Panel

1. After reviewing existing entries (Step 4), click **+ Add New Time**.
2. The Add/Edit modal opens with the **Task** already selected.
3. Fill in **Hours**, **Date**, **Role**, **Billable**, and **Notes**.
4. Click **Save**.

## 6. Review and Submit Your Timesheet

At the end of the week, open the **My Timesheets** tab to review all time entries created via Quick Time Entry. Each **Save** in Quick Time Entry creates a separate row. Review your entries, make any adjustments, and submit your timesheet for approval.

## 7. Key Features

### Built-in Timer

Track time in real time with Play, Pause, and Stop controls. The timer persists across page navigation.

### Multiple Access Points

Log time from the Klient Home page, Utility Bar, Global Action, or the Task Side Panel.

### Flexible Formats

Enter hours as `1.5`, `1,5`, or `1:30` — whichever format you prefer.

### Custom Fields

Your admin can add additional fields to the Quick Time Entry form via the Timesheet Detail field set.

## 8. Quick Reference

| Action | How |
| --- | --- |
| Log time quickly | Open Quick Time Entry from Home page → fill fields → **Save** |
| Start timer | Select **Project** + **Task** → click **Play** |
| Review task time | **Project Workspace** → Task Side Panel → **Time** tab |
| Submit timesheet | **My Timesheets** tab → Review → **Submit** |

## 9. Troubleshooting

| Issue | Cause | Solution |
| --- | --- | --- |
| "You need to be assigned to this project/task to enter time" | You don't have a Project Assignment or Project Role on this project. | Contact your project manager to be assigned to the project with a role. |
| Timer Play button is disabled | A Project and Task must be selected before starting the timer. | Select a **Project** and **Task** first, then click **Play**. |
