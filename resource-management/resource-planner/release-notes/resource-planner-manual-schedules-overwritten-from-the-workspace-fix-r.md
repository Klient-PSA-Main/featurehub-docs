---
title: "Resource Planner - Manual Schedules Overwritten from the Workspace Fix - Release Notes - 51.14"
type: "Release Notes"
feature: "Resource Planner"
category: "Resource Management"
published: "2026-11-30"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cxOs0AI"
keywords: "Resource Planner, Manual scheduling mode, task assignment hours, Task Assignment Schedule, Edit Schedule, Workspace Assignment View, schedules overwritten, fix, create resource error, cannot create resource, flow, automation, Apex, data load, holiday tasks, FIELD_CUSTOM_VALIDATION_EXCEPTION, Hours and % of work schedule cannot be edited directly on a task in Manual scheduling mode"
---

# Resource Planner - Manual Schedules Overwritten from the Workspace Fix - Release Notes - 51.14

> Before, editing hours in the Workspace Assignment View on a Manual-mode task rebuilt its schedules, overwriting the hours set in the Resource Planner for every resource on the task. Now Manual-mode hours change only in t

*Release Notes · [Resource Planner](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cxOs0AI)*

---

Release 51.14 — Fix

# Resource Planner: Manual Schedules Overwritten from the Workspace Fix

Before, editing hours in the Workspace Assignment View on a Manual-mode task rebuilt its schedules, overwriting the hours set in the Resource Planner for every resource on the task. Now Manual-mode hours change only in the Resource Planner; elsewhere they show as locked.

#### 🚨 Upgrade Considerations 🚨

- **Admin action:** check for flows, Apex code or data loads that create Task Assignments with hours on Manual-mode tasks, such as holiday tasks added when a resource is created, because these are now rejected and the whole save fails, including the record that started it.
- **Admin action:** if one fails with "Hours and % of work schedule cannot be edited directly on a task in Manual scheduling mode", change it to create the assignment with 0 hours and % of Work Schedule blank, then add its Task Assignment Schedule records with the hours, which update the assignment's Hours automatically.

*Learn more: [Scheduling Modes](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000006ILKAY)*

*Release 51.14 — November 11, 2026*
