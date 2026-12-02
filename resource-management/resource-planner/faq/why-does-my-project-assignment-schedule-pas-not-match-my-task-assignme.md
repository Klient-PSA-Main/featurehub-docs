---
title: "Why does my Project Assignment Schedule (PAS) not match my Task Assignment Schedule (TAS)?"
type: "FAQ"
feature: "Resource Planner"
category: "Resource Management"
published: "2026-10-20"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008yDVKAY"
keywords: "resource planner, PAS, TAS, sync schedules, project assignment schedule, task assignment schedule, mismatch, planned hours change unexpectedly, project assignment created or deleted, planned hours reset, Sync Task Scheduled Hours not updating planned hours, baseline"
---

# Why does my Project Assignment Schedule (PAS) not match my Task Assignment Schedule (TAS)?

> Sync Schedules is one-way: TAS → PAS. PAS edits do not flow to TAS. Always schedule at the TAS (task) level to keep both in sync.

*FAQ · [Resource Planner](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008yDVKAY)*

---

## Question

Why does my Project Assignment Schedule (PAS) not match my Task Assignment Schedule (TAS)?

## Answer

The sync between PAS and TAS is controlled by the **Sync Project/Task Schedules** checkbox (Krow__Sync_Project_Task_Schedules__c) on the Klient Project record. When enabled, sync is one-way only: TAS updates flow up to PAS, but PAS changes do NOT flow down to TAS. If you edit hours at the PAS level, those changes will not be reflected in the underlying Task Assignment Schedules. To keep both in sync, always make scheduling changes at the TAS (task) level.

The sync runs for the whole project, not for one person. Whenever a task schedule on the project changes — for example a person is added to a task, or a Project Assignment is deleted — every Project Assignment on the project is re-synced. Each person’s Project Assignment Schedules are reset to the total of their Task Assignment Schedules, in every week, past and future. An hour you edit directly on a Project Assignment Schedule is kept only until the next task schedule change anywhere on the project.

This means planned hours on a Project Assignment are not a baseline: they move whenever the task assignments move. If you want to use Project Assignment planned hours as a baseline, do not enable **Sync Project/Task Schedules** on that project. Keep in mind that with the setting unticked, planned hours no longer follow the task schedules at all.

Question: Why does my Project Assignment Schedule (PAS) not match my Task Assignment Schedule (TAS)? Answer: The sync between PAS and TAS is controlled by the **Sync Project/Task Schedules** checkbox (Krow__Sync_Project_Task_Schedules__c) on the Klient Project record. When enabled, sync is one-way only: TAS updates flow up to PAS, but PAS changes do NOT flow down to TAS. If you edit hours at the PAS level, those changes will not be reflected in the underlying Task Assignment Schedules. To keep both in sync, always make scheduling changes at the TAS (task) level.
