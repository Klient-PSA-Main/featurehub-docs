---
title: "Task Side Panel - eLearning"
type: "eLearning"
feature: "Task Side Panel"
category: "Klient PSA Basics"
published: "2026-08-06"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008wLNKAY"
keywords: "task side panel, elearning, training, course, task editing, resource scheduling, time tracking, keyboard shortcuts, klient psa"
---

# Task Side Panel - eLearning

> Interactive course on the Task Side Panel: keyboard shortcuts and unsaved-change protection, auto-status logic, the five scheduling modes and the over-scheduling warning, time logging guards, the collaboration tabs, and 

*eLearning · [Task Side Panel](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008wLNKAY)*

---

The Task Side Panel is where a task actually gets worked on. It slides in beside whatever you were looking at — a board, a list, a Gantt — and gives you the whole task: its fields, who is scheduled on it, the time logged against it, its notes, files, checklist and subtasks, without ever losing your place.

It is deep. This course covers the tabs you will use daily, the behaviours that catch people out, and what an administrator can change.

## In this course you'll learn

- How to move around the panel, and the keyboard shortcuts worth learning
- How the Details tab edits fields — and why status sometimes changes by itself
- How scheduling works, including the five scheduling modes and the capacity warning
- How time is logged, and when it is blocked
- What the collaboration tabs are for, and who can delete a task

## Moving Around the Panel

The panel opens from several places in Klient PSA and behaves the same in all of them, so what you learn once transfers everywhere. The tabbed bar across the top is how you move between everything the task holds.

![The Task Side Panel sliding in beside the Workspace, showing the tabbed navigation bar across the top with DETAILS, PREDECESSOR, SCHEDULE, TIME and the other task tabs.](https://klient.com/wp-content/uploads/2026/07/task-side-panel-workspace-details-tab-tabbed-navigation.png)

Which tabs you get depends on where you opened the panel from. The Workspace view exposes PREDECESSOR, while the Kanban view offers FILES and SUBTASKS instead.

![A stacked comparison of the Task Side Panel showing the PREDECESSOR tab available in the Workspace view versus the FILES and SUBTASKS tabs available in the Kanban view.](https://klient.com/wp-content/uploads/2026/07/task-side-panel-workspace-vs-kanban-tabs.png)

### Keyboard shortcuts

If you work through tasks in volume, these are the difference between a fast afternoon and a slow one.

#### Save — Ctrl+S (Cmd+S on Mac)

Saves your changes and leaves the panel open, so you can carry on in another tab of the same task.

#### Save and close — Ctrl+Shift+S (Cmd+Shift+S)

The one to build a habit around when you are working down a list — it commits and returns you to where you were in a single stroke.

#### Close — Escape

Closes the panel. If you have unsaved changes you will be asked whether to discard them rather than losing them silently — so Escape is safe to press.

#### Delete task — Ctrl+Delete (Cmd+Backspace)

Opens the delete flow. Only available if you are allowed to delete the task — see the last lesson.

### Unsaved changes are protected

The panel watches for edits. Close it with changes pending and it asks whether to discard them. That is why you can navigate freely without first checking whether you saved.

## The Details Tab

Details is the task's field form. Which fields appear is driven by a **field set**, so what you see reflects what your organization decided matters — two orgs will not show the same form.

![The Details tab showing the editable task form with fields including Parent Task, Start Date, Due Date, Task Type, Status, Priority and Estimated Hours.](https://klient.com/wp-content/uploads/2026/07/task-side-panel-details-tab-editable-form-scaled.png)

- **Inline name editing** — change the task name in place, without opening a separate form.
- **Rich text expand** — long text fields open into a larger modal so you can write properly instead of fighting a two-line box.
- **Date validation** — dates are checked as you enter them, so an end date before a start date is caught at the point of entry rather than on save.

![The Rich Text Area expand modal open over the Task Side Panel, giving a full-screen editing area with a formatting toolbar.](https://klient.com/wp-content/uploads/2026/07/task-side-panel-rich-text-expand-modal-scaled.png)

### Status can change by itself

This is the behaviour that surprises people most. Status is driven automatically from **Percent Complete**:

- **0%** → Not Started
- **1–99%** → In Progress
- **100%** → Completed

So setting a task to 100% completes it, and moving a completed task back to 60% reopens it as In Progress. If you are wondering why a status "changed on its own", check what happened to Percent Complete — the two are not independent.

## The Schedule Tab

This is the richest tab: who is on the task, for how long, and how those hours are calculated.

![The Schedule tab showing the Add Resource search field above the Assigned Resources table, with sortable columns and inline date and hour editing.](https://klient.com/wp-content/uploads/2026/07/task-side-panel-schedule-tab-assigned-resources.png)

### Choose how hours are calculated

The **scheduling mode** decides how resource hours are derived. There are five:

- **Normal**
- **Fixed Effort**
- **Fixed Duration**
- **% Actual Workday**
- **Manual**

They answer different questions — whether the total effort is the fixed quantity, whether the elapsed time is, or whether you are simply typing the numbers yourself. Pick the mode that matches how the work was actually agreed, because it changes what happens when dates move.

### Getting people onto the task

#### Add resources and roles

Search for a resource to add them, or select by **role**. There is a **Team Assignment** route for putting a group on at once, and a **Show Community Users** option when the people you need are community users rather than internal staff.

![The Schedule tab Add Resource search field with its dropdown open, listing matching project resources with profile photos alongside a team result.](https://klient.com/wp-content/uploads/2026/07/task-side-panel-add-resource-search-dropdown.png)

**Available Resources** helps you find someone who actually has capacity, rather than adding a name and discovering the problem later — it lists scheduled and available hours side by side.

![The Available Resources section showing a table of Resource, Role, Scheduled Hours and Available Hours columns with an Add button on each row.](https://klient.com/wp-content/uploads/2026/07/task-side-panel-available-resources-section-scaled.png)

#### The over-scheduling warning

If the hours you are scheduling exceed a resource's available capacity, a confirmation dialog appears before it is committed.

It is a warning, not a block — sometimes over-scheduling is a deliberate decision. But it is the moment to check that you meant it, because after this point the over-allocation is invisible until somebody reports being underwater.

#### Swap and reassign

You can reassign a task's resource directly from this tab — no need to remove one person and rebuild the assignment for another. This is the right tool when someone goes on leave or a task changes hands.

#### Notify the person

An **email notification** option lets you tell the resource they have been assigned. Worth using — an assignment nobody knows about is not really an assignment.

#### Adjusting after the fact

The assigned resources table supports inline editing and per-row actions.

![The Assigned Resources table with a row action menu expanded, showing Edit Schedule, Assignment Split, Align Schedule with Logged and Time and Actuals.](https://klient.com/wp-content/uploads/2026/07/task-side-panel-row-action-menu.png)

**Align Scheduled with Logged** pulls the schedule back into line with what actually happened, and **Assignment Split** divides an assignment where the work genuinely broke into parts. **Time and Actuals** shows you what has really been spent.

Align Scheduled with Logged asks for a date range first, and warns you before it commits — the change cannot be undone.

![The Align Schedule with Logged Hours modal showing Clear From and Clear Until date fields and a red warning that the action is irreversible.](https://klient.com/wp-content/uploads/2026/07/task-side-panel-align-schedule-logged-hours-modal.png)

## The Time Tab

Time logged against the task, in one place. The tab label itself carries a **total time badge** — a formatted hours figure — so you can see the total without opening the tab at all.

Inside, you manage time entries directly, with the detail fields your organization configured through a field set.

### Two things that will stop you

- **Timesheet protection** — time that belongs to a submitted or approved timesheet is protected. You cannot quietly edit history that has already been through approval.
- **Archived project prevention** — time cannot be logged against an archived project. If logging is refused, check the project's state before assuming the task is at fault.

There is also a **timer widget**, for timing work as you do it rather than reconstructing it from memory at the end of the week.

![The Time tab showing the timer widget with play and stop buttons, a total time display, the Add New Time button, and a list of existing time entries.](https://klient.com/wp-content/uploads/2026/07/task-side-panel-time-tab-timer-widget.png)

## Collaboration, Deletion, and Setup

Beyond Details, Schedule and Time, the panel carries a set of tabs that hold everything else about the task.

#### Predecessor and Repeat

**Predecessor** manages what must finish before this task can run. **Repeat** handles tasks that recur rather than happening once.

![The Predecessor tab listing predecessor tasks with their names and lag values, used for scheduling dependencies in the Workspace.](https://klient.com/wp-content/uploads/2026/07/task-side-panel-predecessor-tab-dependencies.png)

#### Notes, Files and Chatter

**Notes** for working notes, **Files** for attachments, and **Chatter** for the conversation — the record of why decisions were made.

#### Checklist and Subtasks

**Checklist** for steps within the task, **Subtasks** for work that deserves to be tracked as tasks in its own right. The CHECKLIST tab carries a counter badge so you can see progress without opening it.

![The Checklist tab showing checklist items with checkboxes and the CHECKLIST tab label carrying a blue counter badge.](https://klient.com/wp-content/uploads/2026/07/task-side-panel-checklist-tab-counter-badge.png)

#### Spend

**Spend** covers costs booked against the task, beyond the hours logged on the Time tab.

![The Spend tab showing read-only financial fields including Estimated Hours, Scheduled Hours, Total Hours Logged and Budgeted Cost.](https://klient.com/wp-content/uploads/2026/07/task-side-panel-spend-tab-financial-metrics.png)

### Who can delete a task

The delete button is not shown to everyone. It appears for the **Project Admin** (always), the **Task Owner**, and the **Project Owner** — and is hidden for everyone else. An additional setting, **Enable Task Status Updates Only**, can restrict it further.

So "I cannot see the delete button" is usually correct behaviour rather than a fault. Deleting opens a confirmation modal first, which tells you how many tasks and subtasks will go with it.

![The Delete Task confirmation dialog listing the affected task and subtask names with a count, and Cancel and Delete buttons.](https://klient.com/wp-content/uploads/2026/07/task-side-panel-delete-task-confirmation-modal-scaled.png)

### What an administrator controls

- **Tab visibility** — which tabs appear at all.
- **Field set customization** — which fields show on Details and on the time entry form.
- **Default tab** — the panel can open on Time or on Schedule. If *both* are set, **Time wins**; if neither is set, it opens on **Details**.

Tab visibility and the field sets are both set in Salesforce Setup rather than in the panel itself.

![The Klient User Configuration custom setting in Salesforce Setup, showing the checkbox fields that disable individual Task Side Panel tabs.](https://klient.com/wp-content/uploads/2026/07/task-side-panel-klient-user-configuration-tab-toggles-scaled.png) ![The Salesforce field set editor for Task Detail on the Klient Task object, showing available and selected fields.](https://klient.com/wp-content/uploads/2026/07/task-side-panel-task-detail-field-set-editor-scaled.png)

You set a task's Percent Complete to 100 and its Status changes to Completed without you touching it. Why?

- A validation rule fired
- Auto-status logic drives Status from Percent Complete — 0% is Not Started, 1-99% In Progress, 100% Completed
- The task owner changed it at the same time
- Completing the last subtask closed the parent

Status and Percent Complete are linked by design. It works in both directions too — moving a completed task back to 60% reopens it as In Progress. When a status appears to change by itself, look at Percent Complete first.

A user reports the delete button is missing from the panel. What is the most likely explanation?

- The task belongs to an archived project
- They are not the Task Owner, Project Owner or a Project Admin — delete is deliberately hidden for everyone else
- The panel opened on the wrong default tab
- They have unsaved changes pending

Delete visibility is permission-based: Project Admin always, plus the Task Owner and Project Owner. Everyone else does not see it, and **Enable Task Status Updates Only** can restrict it further. A missing delete button is usually the system working correctly.

The over-scheduling warning prevents you from assigning hours beyond a resource's capacity.

- True
- False

False. It is a confirmation dialog, not a block — over-scheduling is sometimes a deliberate call. It exists to make sure the decision is conscious, because after you confirm, the over-allocation is invisible until someone says they are underwater.

An administrator has ticked both "default to Time tab" and "default to Schedule tab". Which opens?

- Time — it takes precedence when both are set
- Schedule — the later setting wins
- Details — conflicting settings fall back to the default
- Whichever tab the user opened last

Time takes precedence when both are selected. If neither is set, the panel opens on Details.

You cannot log time on a task. Which of these could be the reason? Select all that apply.

- The project is archived — time logging is prevented on archived projects
- The time belongs to a submitted or approved timesheet, which is protected
- The task is in Not Started status
- The task has no predecessor set

Archived-project prevention and timesheet protection are the two guards on the Time tab. Neither task status nor predecessors stop you logging time — so if logging is refused, check the project's state and whether that time has already been through approval.
