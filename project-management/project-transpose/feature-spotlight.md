---
title: "Project Transpose"
type: "Feature Spotlight"
feature: "Project Transpose"
category: "Project Management"
published: "2026-03-13"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009Ic1KAE"
keywords: "Salesforce project scheduling, project date transpose, Klient PSA project management, shift project dates Salesforce, reschedule project tasks, task rescheduling, project timeline"
---

# Project Transpose

> Project Transpose lets you shift all project task dates at once or selectively move specific tasks with their dependencies in Klient PSA for Salesforce.

*Feature Spotlight · [Project Transpose](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009Ic1KAE)*

---

Klient Feature Spotlight

# Project Transpose: Reschedule Entire Projects or Specific Tasks in Seconds

Shift all project task dates at once or selectively move specific tasks with their dependencies in Klient PSA.

Published on March 9, 2026

Project timelines shift constantly. A client pushes back a start date, an internal dependency slips, or a new priority forces a schedule change. When that happens, project managers face the tedious work of manually updating every task date across the project plan.

Klient PSA - Project Transpose solves this by letting you shift all task dates in a project at once, or selectively choose specific tasks and their dependencies to move. You pick a new target date or specify an offset (days, weeks, or months), and Project Transpose recalculates every selected task automatically.

Project managers, resource planners, and delivery leads who work in Salesforce benefit immediately. Instead of editing tasks one by one, they reschedule an entire project in seconds.

## How to Shift Project Dates in Klient PSA

Project Transpose is available wherever you manage projects in Klient PSA. You can launch it from the Project record, the Project Workspace, or the Global Workspace. For teams that automate scheduling workflows, a Flow Action is also available.

### Launch Project Transpose from Multiple Entry Points

The Transpose Project quick action is available directly on the Klient Project (Krow__Project__c) record toolbar. Click it to open the Transpose modal with the current project already selected. From the Project Workspace, the transpose option skips the project selection step entirely since the context is already set. In the Global Workspace, a project selector appears first so you can choose which project to transpose.

### Choose Exactly Which Tasks to Move

You can transpose the entire project, which shifts every task date at once, or transpose specific tasks. When you select specific tasks, the Task Selection Tree displays a hierarchical, expandable view with chevron controls. Each row shows the task name, start date, and due date so you can verify exactly what will change. Parent tasks, children, and dependent tasks are all represented in the tree, giving you full control over which portions of the schedule to adjust.

### Pick a Transpose Method That Fits Your Scenario

Project Transpose offers two methods for calculating new dates:

1. **Transpose to a Specific Date** - Select a new start date and all chosen tasks shift relative to that anchor point.
2. **Transpose by Number of Days** - Enter a time value, choose a time unit (Days, Weeks, or Months), and set the direction (Earlier or Later). Tasks shift by the calculated offset.
3. **Review the selection** - Confirm your task selection and transpose method before executing.
4. **Execute the transpose** - Klient PSA recalculates all selected task dates and saves them.
5. **Verify results** - A success toast confirms "Successfully transposed {N} tasks" and Task Assignment Schedules auto-redistribute for tasks not in Manual mode.

## Key Benefits for Project Managers

#### Reschedule in Seconds, Not Hours

Shifting an entire project plan no longer requires editing each task individually. One action updates every date, preserving the relative spacing between tasks.

#### Precise Control Over What Moves

The Task Selection Tree displays your project hierarchy. When you select a task, the entire branch moves with it — including its parent tasks, child tasks, and dependent tasks. This lets you shift a logical group of related tasks together while leaving the rest of the schedule untouched.

#### Automatic Resource Schedule Updates

When tasks move, their Task Assignment Schedules automatically redistribute to match the new dates. This keeps resource allocations accurate without any additional manual work, as long as the assignment is not set to Manual mode.

## How Project Managers Reschedule Work Today

Consider a common scenario: a client asks to push a project start date out by two weeks. Here is how that plays out with and without Project Transpose.

#### The Traditional Workflow

Without a bulk rescheduling tool, project managers must:

1. Open the project plan and identify every task that needs to move.
2. Calculate new start and due dates for each task individually.
3. Edit each task record, updating the date fields one at a time.
4. Verify that dependent tasks still align after the changes.
5. Manually adjust resource assignments and schedules to reflect the new dates.

This process is slow, error-prone, and risks breaking task dependencies or misaligning resource schedules.

#### With Klient PSA - Project Transpose

With Project Transpose, the same change takes seconds:

1. Open Project Transpose from the project record, Project Workspace, or Global Workspace.
2. Select "Transpose Entire Project" or pick specific tasks from the tree.
3. Enter the offset (2 weeks later) or pick the new start date, then confirm.

All selected tasks shift together, dependencies stay intact, and Task Assignment Schedules update automatically.

### What Changes

Project Transpose replaces the repetitive, task-by-task editing process with a single bulk action. The relative spacing between tasks is preserved, so dependencies and sequencing remain correct after the shift.

Teams can adopt Project Transpose immediately since it works alongside existing project management workflows in Klient PSA. The Flow Action (Transpose Project Dates) also enables automation scenarios where schedule shifts are triggered by external events or approval processes.

By removing the manual effort of rescheduling, project managers spend less time on administrative date updates and more time on delivery. Schedules stay accurate, resources stay aligned, and timeline changes happen with confidence.

### Screenshots

![Screenshot of the Transpose Project modal displaying hierarchical task tree with Start Date and Due Date columns](https://klient.com/wp-content/uploads/2026/07/project-transpose-s1-specific-tasks-task-tree-scaled.png)

Select specific tasks to transpose using the hierarchical tree view

![Screenshot showing Time Value, Time Unit, and Direction fields for transposing project tasks by number of days](https://klient.com/wp-content/uploads/2026/07/project-transpose-s2-number-of-days-direction-scaled.png)

Choose to shift dates by days, weeks, or months in either direction

Project Transpose Feature Spotlight — Klient PSA

For questions or support, contact your Salesforce Administrator or visit Klient Support
