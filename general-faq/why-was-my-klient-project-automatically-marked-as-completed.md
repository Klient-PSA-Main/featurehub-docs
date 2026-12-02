---
title: "Why was my Klient Project automatically marked as Completed?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIvhCAG"
keywords: "project automatically completed, project auto complete at 100%, completion percentage method, task completion method, hours incurred planned, hours incurred eac, milestone completion, custom % complete field, project marked complete unexpectedly, how project percent complete calculated, % complete api name"
---

# Why was my Klient Project automatically marked as Completed?

> A Klient Project will auto-complete when its **% Complete** value reaches 100%. Klient calculates the **% Complete** of a project based on the selected **Completion % Method**, which can have one of the following values.

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIvhCAG)*

---

## Question

Why was my Klient Project automatically marked as Completed?

## Answer

A Klient Project will auto-complete when its **% Complete** value reaches 100%. Klient calculates the **% Complete** of a project based on the selected **Completion % Method**, which can have one of the following values.

**Task Completion (Default)**
The **Project Completion %** is incremented as Tasks are completed, calculating evenly based on the number of project Tasks, regardless of hours assigned to each task.

Example:

- Task A (milestone) is 100% complete.
- Task B (2 weeks, 150 hours) is 50% complete.
- Task C (1 week, 50 hours) is not started (0% complete).
- Task D (milestone) is not started (0% complete).

Each task represents **25%** of the project (100% / 4 tasks).
Task A represents **25%** project completion (100% of 25%) and Task B represents **12.5%** project completion (50% of 25%).
The project shows as **37.5% complete** (25% + 12.5% = 37.5%).

**Hours Incurred (Planned)**
With this method, the **Project Completion %** is calculated as follows:
**Billable Hours** / Sum of **Total Schedule Hours** from all Project Assignments.

**Hours Incurred (EAC)**
This method uses the following calculation:
Billable Hours / EAC
Where Estimated Hours at Completion = Actual Hours + Estimated Hours to Complete

**Milestone**
With this method, the **Project Completion %** is incremented as Milestones are completed, calculating evenly based on the number of Milestone Tasks.
The calculation is similar to the Task Completion method, except that only **Milestone Tasks** are taken into consideration.

**Custom**
Here, you can define a custom field to determine how to calculate the **Project % Complete** value. This custom field is then referenced in a custom setting found under the **Klient Configuration > % Complete API Name**.
