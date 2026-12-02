---
title: "How is the Completion % calculated for projects and tasks?"
type: "FAQ"
feature: ""
category: ""
published: "2024-07-11"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000000H7JKAU"
keywords: "percent complete, % complete, task completion, completion percentage, complete field, how completion is calculated, task percent complete"
---

# How is the Completion % calculated for projects and tasks?

> The **Completion %** field indicates to which percentage a project or task is currently completed. This value updates based on your project's or task's progression and configuration. Once it reaches 100%, the record's **

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000000H7JKAU)*

---

## Question

How is the value of the **Completion %** field calculated for Klient Projects and Klient Tasks?

## Answer

The **Completion %** field indicates to which percentage a project or task is currently completed. This value updates based on your project's or task's progression and configuration. Once it reaches 100%, the record's **Status** is automatically set to **Completed**. It is therefore crucial that you set it up properly to avoid projects and tasks being incorrectly marked as completed.

## Klient Projects

For **Klient Projects**, the Completion % value is calculated using the selected **Completion % Method**. Let's look at how each available option works.

### []Task Completion

With this method, The **Project Completion %** is incremented as tasks are completed, based on the number of root tasks. This is the default method for all Klient Projects.

**Example:**

Project Acme has 4 tasks:

- Task A is 100% complete.
- Task B is 50% complete.
- Task C is not started (0% complete).
- Task D is not started (0% complete).

Each task represents **25%** of the project (100% / 4 tasks).
Task A represents **25%** project completion (100% of 25%) and Task B represents **12.5%** project completion (50% of 25%).
Project Acme shows as **37.5% complete** (25% + 12.5% = 37.5%).

### Hours Incurred (Planned)

With this method, the **Project Completion %** is calculated as follows:
**Billable Hours** / Sum of **Total Schedule Hours** from all Project Assignments.

>

**Note:** This Completion % Method is based on billable hours. As a result, hours logged on non-billable tasks will not be taken into account when calculating completion. This method should not be used with non-billable projects.

**Example:**

You assign three resources to Project Acme and plan hours as follows. All hours are considered billable.

- 20 hours for Roxanne Green
- 30 hours for Blake Gurpreet
- 10 hours for Eva Pink

This week, each resource logged **6 hours** on Project Acme. However, Eva forgot to submit her timesheet for approval.

There is a total of **60 scheduled hours** for this project (20 + 30 + 10 = 60 hours).
So far, 18 hours have been logged against the project (3 resources * 6 hours = 18 hours). However, since Eva's 6 hours have not been approved yet, they are not considered in the calculation. This means there are currently **12 billable hours **(18 hours - 6 unapproved hours = 12 hours).
Project Acme shows as **20% complete** (12 billable hours / 60 total scheduled hours = 20%). Once Eva's timesheet is approved, it will be 30% complete (18 billable hours / 60 total scheduled hours = 30%).

### Hours Incurred (EAC)

This method uses the following values to calculate the **Project Completion %**:
**Billable Hours** / **Estimated Hours at Completion**
Where Estimated Hours at Completion = **Actual Hours** + **Estimated Hours to Complete**

The Klient Project field** Estimated Hours to Complete** contains the sum of values in the field of the same name for all related Klient Tasks.

>

**Note:** the Klient Task field **Estimated Hours to Complete** does not update automatically as hours are logged against the task. Its value must be entered and updated manually.

**Example:**

Project Acme has 3 tasks:

- Task A is estimated at **10 hours to complete**.
- Task B is estimated at **18 hours to complete**.
- Task C is estimated at **12 hours to complete**.

Today, Roxanne Green logs **2 billable hours** against Task A and **6 billable hours** against Task B. She also updates the Estimated Hours to Complete values by subtracting her worked hours:

- Task A has now **8 Estimated Hours to Complete** (10 hours - 2 hours = 8 hours).
- Task B has now **12 Estimated Hours to Complete** (18 hours - 6 hours = 12 hours).
- Task C remains at **12 Estimated Hours to Complete**.

At the end of the day, Project Acme has **8 Billable Hours** and **40 Estimated Hours at Completion** (8 Actual Hours + (8 + 12 + 12) Estimated Hours to Complete = 40 hours).
This means that the **Project Completion %** is currently **20% **(8 Billable Hours / 40 Estimated Hours at Completion = 20%).

### Milestone

With this method, the **Project Completion %** is incremented as the value in the **Milestone Completion %** field is updated for tasks marked as Milestones.
The calculation is similar to the Task Completion method, except that only **Milestone Tasks** are taken into consideration.

**Example:**

Project Acme has 5 tasks:

- Task A is 100% complete.
- Task B is 50% complete.
- Task C is not started (0% complete).
- Milestone Task D is 100% complete.
- Milestone Task E is not started (0% complete).

In this case, only **Task D and E** are used to calculate the project's completion because they are the only ones marked as **Milestones**.
Both tasks represent 50% of the project each (100% / 2 tasks), meaning that Project Acme is currently **50% complete**.

### Custom

The Custom method allows you to select a custom field of your choice to calculate the **Project Completion %**. When you use this option, you must enter the API name of a custom field in the **Klient Configuration** custom setting **% Complete API Name**.

!

The selected field must be a **Klient Project** field of the **Percent** data type.

## Klient Tasks

Each Klient Task also has its own **% Complete** field that updates as your work progresses. If you are using the **Task Completion** method for your project it is important to understand how your tasks get completed, because this directly affects the **Project Completion %**.

Many factors can determine the behavior of the % Complete field:

- Marking a Klient Task as **Completed** automatically sets its **% Complete** value to 100.
- If a Klient Task has subtasks, the **% Complete** value will update as subtasks are completed, following the calculations described under [Task Completion](#TaskCompletion). A parent task will be automatically marked as **Completed** when all its subtasks are completed.
- If the **Enable Task Completion from Checklists** box is checked for the task and you create a Task Checklist, the **% Complete** value will be determined by the number of completed checklist items. The task's Status will be automatically set to **Completed** when all items are checked off.
