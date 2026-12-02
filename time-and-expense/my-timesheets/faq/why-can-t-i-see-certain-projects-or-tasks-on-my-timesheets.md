---
title: "Why can't I see certain projects or tasks on My Timesheets?"
type: "FAQ"
feature: "My Timesheets"
category: "Time & Expense"
published: "2026-02-26"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N3000000938LKAQ"
keywords: "missing projects, missing tasks, can't see project, close time entry, project assignment"
---

# Why can't I see certain projects or tasks on My Timesheets?

> Project and task visibility depends on your Project Assignment being active, the Close Time Entry flag being FALSE at all levels (Project, Assignment, Task), and your assignment status being Booked. I

*FAQ · [My Timesheets](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N3000000938LKAQ)*

---

## Question

Why can't I see certain projects or tasks on My Timesheets?

## Answer

Project and task visibility depends on your Project Assignment being active, the Close Time Entry flag being FALSE at all levels (Project, Assignment, Task), and your assignment status being Booked. If Display Assigned Tasks Only is enabled, you only see tasks where you have a Task Assignment.

Project and task visibility on My Timesheets depends on several factors:

- **Project Assignment:** You must have an active Project Assignment on the project (Krow__Project_Resources__c record)
- **Close Time Entry:** The `Krow__Close_Time_Entry__c` flag must be FALSE on the Project, Project Assignment, AND Task Assignment records
- **Assignment Status:** Your assignment status must be "Booked" (not Draft or Closed)
- **Display Assigned Tasks Only:** If the `Krow__Display_Assigned_Tasks_Only__c` custom setting is enabled, you will only see tasks where you have a Task Assignment

If you still cannot see expected projects or tasks, contact your Project Manager to verify your assignment status and the Close Time Entry settings at all levels (Project, Project Assignment, Task Assignment).
