---
title: "Why does my project show more Planned Hours than Estimated Project Hours?"
type: "FAQ"
feature: "Resource Planner"
category: "Resource Management"
published: "2026-10-05"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cSWL0A2"
keywords: "planned hours higher than estimated project hours, planned hours more than sold hours, extra planned hours, project assignment schedule hours, estimated project hours vs planned hours, sync project task schedules, resource planner planned view"
---

# Why does my project show more Planned Hours than Estimated Project Hours?

> Planned Hours adds up every hour on the project’s Project Assignment Schedules, for every assignment, every week and every status, so it can be higher than Estimated Project Hours even when your tasks add up exactly.

*FAQ · [Resource Planner](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cSWL0A2)*

---

## Question

Why does my project show more Planned Hours than Estimated Project Hours?

## Answer

Planned Hours adds up every hour on the project’s Project Assignment Schedules, for every assignment, every week and every status, so it can be higher than Estimated Project Hours even when your tasks add up exactly.

The three numbers are separate:

- **Estimated Project Hours** (Krow__Estimated_Project_Hours__c) is the budget you enter. Nothing recalculates it.
- **Planned Hours** (Krow__Scheduled_Hours__c) totals the project-level hours, the ones shown in the Resource Planner’s Planned view.
- **Task Scheduled Hours** (Krow__Task_Scheduled_Hours__c) totals the hours on task assignments. This is usually the number that adds up.

Extra Planned Hours usually come from:

- Pipeline, Soft Booked or Closed assignments. They all count, even when a status filter hides them in the Resource Planner.
- Weeks outside the dates you are looking at.
- A resource with project-level hours but no task on the project. Syncing never removes those hours.
- Hours generated from an assignment’s dates, Project Hours or % Effort. They cover the whole date range and don’t subtract holidays or time off.
- **Sync Project/Task Schedules** (Krow__Sync_Project_Task_Schedules__c) unchecked on the project, so task changes no longer reach the project level. When it is checked, task hours copy up to the project level, never down.

To fix it, open the Resource Planner’s Planned view, clear any assignment-status filter, widen the dates to the whole project and remove the extra hours. To line one project back up with its task schedules, run **Sync project schedules from task schedules** in Klient Utilities (the project needs Sync Project/Task Schedules checked). Don’t use Recalculate Hours: it rebuilds logged time from timesheets and never changes Planned Hours.

For example, a project sold at 120 hours shows Planned Hours of 136. The extra 16 hours sit on a Pipeline assignment for a consultant with no task on the project. Removing those hours in the Planned view brings Planned Hours back to 120.

Question: Why does my project show more Planned Hours than Estimated Project Hours? Answer: Planned Hours adds up every hour on the project’s Project Assignment Schedules, for every assignment, every week and every status, so it can be higher than Estimated Project Hours even when your tasks add up exactly. The three numbers are separate: - Estimated Project Hours (Krow__Estimated_Project_Hours__c) is the budget you enter. Nothing recalculates it. - Planned Hours (Krow__Scheduled_Hours__c) totals the project-level hours, the ones shown in the Resource Planner’s Planned view. - Task Scheduled Hours (Krow__Task_Scheduled_Hours__c) totals the hours on task assignments. This is usually the number that adds up. Extra Planned Hours usually come from: - Pipeline, Soft Booked or Closed assignments. They all count, even when a status filter hides them in the Resource Planner. - Weeks outside the dates you are looking at. - A resource with project-level hours but no task on the project. Syncing never removes those hours. - Hours generated from an assignment’s dates, Project Hours or % Effort. They cover the whole date range and don’t subtract holidays or time off. - Sync Project/Task Schedules (Krow__Sync_Project_Task_Schedules__c) unchecked on the project, so task changes no longer reach the project level. When it is checked, task hours copy up to the project level, never down. To fix it, open the Resource Planner’s Planned view, clear any assignment-status filter, widen the dates to the whole project and remove the extra hours. To line one project back up with its task schedules, run Sync project schedules from task schedules in Klient Utilities (the project needs Sync Project/Task Schedules checked). Don’t use Recalculate Hours: it rebuilds logged time from timesheets and never changes Planned Hours. For example, a project sold at 120 hours shows Planned Hours of 136. The extra 16 hours sit on a Pipeline assignment for a consultant with no task on the project. Removing those hours in the Planned view brings Planned Hours back to 120.
