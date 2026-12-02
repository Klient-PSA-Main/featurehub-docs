---
title: "Why do finished projects still appear on the Resource Planner, My Schedule and the Revenue Recognition page?"
type: "FAQ"
feature: "Resource Planner"
category: "Resource Management"
published: "2026-10-14"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000czTt0AI"
keywords: "completed projects still on resource planner, old projects on my schedule, archived project still showing, remove finished project from planner, exclude from planner, revenue recognition shows completed projects, include in rev rec, show archived projects on planner, task status custom field completed, hide completed projects"
---

# Why do finished projects still appear on the Resource Planner, My Schedule and the Revenue Recognition page?

> Finishing a project doesn’t remove it: by default the Resource Planner and My Schedule hide a project only when it is Archived or Excluded from Planner or its assignments are Closed, and Revenue Recognition only when it 

*FAQ · [Resource Planner](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000czTt0AI)*

---

## Question

Why do finished projects still appear on the Resource Planner, My Schedule and the Revenue Recognition page?

## Answer

Finishing a project doesn’t remove it: by default the Resource Planner and My Schedule hide a project only when it is Archived or Excluded from Planner or its assignments are Closed, and Revenue Recognition only when it is Archived or Include in Rev Rec is unchecked.

Task status is not one of these filters: a status kept in a custom field never hides a project, and the standard task Status hides one only through **Completion % Method** (Krow__Completion_Method__c) Task Completion. With that method, completing every task sets the project’s **% Complete** (Krow__Project_Complete__c) to 100, which sets **Project Status** (Krow__Project_Status__c) to Complete and checks Archived unless **Disable Auto Archive** (Krow__Disable_Auto_Archive__c) is checked in Klient Configuration.

**Resource Planner and My Schedule** rows come from Project Assignments. A project’s assignments are left out when:

- **Archived** (Krow__Archived__c) is checked, unless the user has **Show Archived Projects on Planner** (Krow__Show_Archived_Projects_on_Planner__c) in Klient User Configuration, which shows archived projects except Canceled ones;
- **Exclude from Planner** (Krow__Exclude_from_Planner__c) is checked;
- the project is a template;
- the Project Assignment **Status** is Closed (unless you filter on Project Assignment Status), or the resource is inactive.

The Utilization view keeps Closed assignments and also shows archived projects whose status is Complete. **Project Status** Complete hides a project only when **Hide Completed Projects** is on. **Hide Completed Tasks** reads the standard task Status (Completed), so a status kept in a custom field has no effect. Close Time Entry plays no part.

**Revenue Recognition** lists projects with **Include in Rev Rec** (Krow__Include_in_Rev_Rec__c) checked that are not Archived and not templates.

For example, to retire Website Redesign, finished in 2024: check Archived and Exclude from Planner, set its Project Assignments to Closed, and uncheck Include in Rev Rec. If you only archive a project and it still shows, check Show Archived Projects on Planner for that user and whether you are in the Utilization view; checking Exclude from Planner removes it from every view.

Question: Why do finished projects still appear on the Resource Planner, My Schedule and the Revenue Recognition page? Answer:

Finishing a project doesn’t remove it: by default the Resource Planner and My Schedule hide a project only when it is Archived or Excluded from Planner or its assignments are Closed, and Revenue Recognition only when it is Archived or Include in Rev Rec is unchecked.

Task status is not one of these filters: a status kept in a custom field never hides a project, and the standard task Status hides one only through **Completion % Method** (Krow__Completion_Method__c) Task Completion. With that method, completing every task sets the project’s **% Complete** (Krow__Project_Complete__c) to 100, which sets **Project Status** (Krow__Project_Status__c) to Complete and checks Archived unless **Disable Auto Archive** (Krow__Disable_Auto_Archive__c) is checked in Klient Configuration.

**Resource Planner and My Schedule** rows come from Project Assignments. A project’s assignments are left out when:

- **Archived** (Krow__Archived__c) is checked, unless the user has **Show Archived Projects on Planner** (Krow__Show_Archived_Projects_on_Planner__c) in Klient User Configuration, which shows archived projects except Canceled ones;
- **Exclude from Planner** (Krow__Exclude_from_Planner__c) is checked;
- the project is a template;
- the Project Assignment **Status** is Closed (unless you filter on Project Assignment Status), or the resource is inactive.

The Utilization view keeps Closed assignments and also shows archived projects whose status is Complete. **Project Status** Complete hides a project only when **Hide Completed Projects** is on. **Hide Completed Tasks** reads the standard task Status (Completed), so a status kept in a custom field has no effect. Close Time Entry plays no part.

**Revenue Recognition** lists projects with **Include in Rev Rec** (Krow__Include_in_Rev_Rec__c) checked that are not Archived and not templates.

For example, to retire Website Redesign, finished in 2024: check Archived and Exclude from Planner, set its Project Assignments to Closed, and uncheck Include in Rev Rec. If you only archive a project and it still shows, check Show Archived Projects on Planner for that user and whether you are in the Utilization view; checking Exclude from Planner removes it from every view.
