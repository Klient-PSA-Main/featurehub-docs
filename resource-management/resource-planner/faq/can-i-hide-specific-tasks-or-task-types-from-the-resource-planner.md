---
title: "Can I hide specific tasks or task types from the Resource Planner?"
type: "FAQ"
feature: "Resource Planner"
category: "Resource Management"
published: "2026-10-13"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000czLp0AI"
keywords: "hide tasks resource planner, filter by task type, hide user stories from planner, task filter resource planner, too many tasks on planner, hide build tasks, resource planner task type filter, exclude tasks from planner, hide completed tasks"
---

# Can I hide specific tasks or task types from the Resource Planner?

> No, the Resource Planner has no filter on tasks or task types: its filters work on resources and projects.

*FAQ · [Resource Planner](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000czLp0AI)*

---

## Question

Can I hide specific tasks or task types from the Resource Planner?

## Answer

No, the Resource Planner has no filter on tasks or task types: its filters work on resources and projects.

The filters cover Resources, Projects, Project Owners, Project Types, Project Status, Project Assignment Status, Accounts, Teams, Skills, Regions, Practices, Locations, Roles, Queues and Utilization. In 51.12 and later you can also filter on lookup fields of Klient Project under **Filter by Project Field (Lookup)**, combined with **Filter Logic**. None of these look at task fields.

Two settings do remove tasks from view:

- **Hide Completed Tasks** in the planner settings hides tasks whose standard **Status** (Krow__Status__c) is Completed. A completion status kept in a custom field is not used.
- **Display Billable Tasks Only On Planners** (Krow__Display_Billable_Tasks_Only_On_Planners__c), in the Klient User Configuration custom setting, shows only Billable tasks in the Scheduled view, for every project.

For example, if Rob’s team marks Build and User Story tasks as Completed once they are delivered, turning on Hide Completed Tasks removes them from his Scheduled view.

Hiding tasks by type is not available. To ask for it, post or vote on the idea in the [Idea Exchange](https://krowsoftware.my.site.com/featurehub/idea-exchange).

Question: Can I hide specific tasks or task types from the Resource Planner? Answer:

No, the Resource Planner has no filter on tasks or task types: its filters work on resources and projects.

The filters cover Resources, Projects, Project Owners, Project Types, Project Status, Project Assignment Status, Accounts, Teams, Skills, Regions, Practices, Locations, Roles, Queues and Utilization. In 51.12 and later you can also filter on lookup fields of Klient Project under **Filter by Project Field (Lookup)**, combined with **Filter Logic**. None of these look at task fields.

Two settings do remove tasks from view:

- **Hide Completed Tasks** in the planner settings hides tasks whose standard **Status** (Krow__Status__c) is Completed. A completion status kept in a custom field is not used.
- **Display Billable Tasks Only On Planners** (Krow__Display_Billable_Tasks_Only_On_Planners__c), in the Klient User Configuration custom setting, shows only Billable tasks in the Scheduled view, for every project.

For example, if Rob’s team marks Build and User Story tasks as Completed once they are delivered, turning on Hide Completed Tasks removes them from his Scheduled view.

Hiding tasks by type is not available. To ask for it, post or vote on the idea in the [Idea Exchange](https://krowsoftware.my.site.com/featurehub/idea-exchange).
