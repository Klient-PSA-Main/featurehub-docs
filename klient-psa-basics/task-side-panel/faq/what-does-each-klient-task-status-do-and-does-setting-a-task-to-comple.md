---
title: "What does each Klient Task Status do, and does setting a task to Completed close it for time entry?"
type: "FAQ"
feature: "Task Side Panel"
category: "Klient PSA Basics"
published: "2026-09-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cP8f0AE"
keywords: "task status definitions, task status values, out of the box task status picklist values, what does completed do, completed closes time entry, does completed stop time entry, status side effects, close time entry, not started, in progress, blocked, canceled, task status meaning"
---

# What does each Klient Task Status do, and does setting a task to Completed close it for time entry?

> No. Completed does not close a Klient Task for time entry. What each out-of-the-box task status changes, and how to stop time being logged.

*FAQ · [Task Side Panel](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cP8f0AE)*

---

## Question

What does each Klient Task Status do, and does setting a task to Completed close it for time entry?

## Answer

**No.** Setting a Klient Task to **Completed** does not close it for time entry. Out of the box, Completed is the only status that changes other fields on the task.

**What each status does**

- **Not Started** (the default) means work has not begun. Moving a task back to Not Started resets **% Complete** to 0.
- **Scheduled**, **In Progress**, **Blocked** and **Priority** are progress labels. They change nothing else.
- **Completed** ticks the **Complete** box, sets **% Complete** to 100 and **Completion Date** to today, and completes the task's open sub-tasks. It does not complete the sub-tasks if **Disable Task Auto-Completion** is ticked in **Klient Trigger Settings**.
- **Canceled** tasks are never flagged as overdue, and they no longer count as open tasks on the project.

Moving a task from Completed to any other status unticks **Complete** and clears the **Completion Date**.

**Status changes that happen on their own**

- Logging hours on a Not Started task moves it to **In Progress**.
- A task becomes **Completed** when its % Complete reaches 100, when all its checklist items are ticked, or when all its sub-tasks are completed.

**How to stop time being logged**

Tick **Close Time Entry** on the task, on the project, or on a single Task Assignment.

To hide every completed task from **My Timesheets** and the mobile timesheet, an administrator can tick **Disable Completed Tasks** under **Setup > Custom Settings > Klient Timesheet Configuration > Manage**. It is off by default.

> **Note:** Custom status values (for example *Done*) are not treated as Completed. The Complete box stays unticked, so those tasks remain on timesheets even when Disable Completed Tasks is on.

**Question:** What does each Klient Task Status do, and does setting a task to Completed close it for time entry?

**Answer:No.** Setting a Klient Task to **Completed** does not close it for time entry. Out of the box, Completed is the only status that changes other fields on the task.

**What each status does**

- **Not Started** (the default) means work has not begun. Moving a task back to Not Started resets **% Complete** to 0.
- **Scheduled**, **In Progress**, **Blocked** and **Priority** are progress labels. They change nothing else.
- **Completed** ticks the **Complete** box, sets **% Complete** to 100 and **Completion Date** to today, and completes the task's open sub-tasks. It does not complete the sub-tasks if **Disable Task Auto-Completion** is ticked in **Klient Trigger Settings**.
- **Canceled** tasks are never flagged as overdue, and they no longer count as open tasks on the project.

Moving a task from Completed to any other status unticks **Complete** and clears the **Completion Date**.

**Status changes that happen on their own**

- Logging hours on a Not Started task moves it to **In Progress**.
- A task becomes **Completed** when its % Complete reaches 100, when all its checklist items are ticked, or when all its sub-tasks are completed.

**How to stop time being logged**

Tick **Close Time Entry** on the task, on the project, or on a single Task Assignment.

To hide every completed task from **My Timesheets** and the mobile timesheet, an administrator can tick **Disable Completed Tasks** under **Setup > Custom Settings > Klient Timesheet Configuration > Manage**. It is off by default.

> **Note:** Custom status values (for example *Done*) are not treated as Completed. The Complete box stays unticked, so those tasks remain on timesheets even when Disable Completed Tasks is on.
