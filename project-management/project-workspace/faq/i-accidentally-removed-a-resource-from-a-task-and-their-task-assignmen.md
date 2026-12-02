---
title: "I accidentally removed a resource from a task and their Task Assignment, with the hours they’d worked, was deleted. How do I get those hours back?"
type: "FAQ"
feature: "Project Workspace"
category: "Project Management"
published: "2026-09-29"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cRTp0AM"
keywords: "removed resource from task, deleted task assignment, restore task assignment, hours worked missing, logged hours, re-add resource, recalculate hours, sync hours"
---

# I accidentally removed a resource from a task and their Task Assignment, with the hours they’d worked, was deleted. How do I get those hours back?

> The hours aren’t lost: the resource’s timesheet entries stay on the task, so add the resource back to the task and recalculate the project’s hours, and Klient PSA rebuilds the new Task Assignment’s logged hours from thos

*FAQ · [Project Workspace](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cRTp0AM)*

---

## Question

I accidentally removed a resource from a task and their Task Assignment, with the hours they’d worked, was deleted. How do I get those hours back?

## Answer

The hours aren’t lost: the resource’s timesheet entries stay on the task, so add the resource back to the task and recalculate the project’s hours, and Klient PSA rebuilds the new Task Assignment’s logged hours from those entries.

- Add the same project resource back to the task with the same role they logged time under, because Klient PSA matches time to an assignment by task, resource, and role.
- Open the **Klient Utilities** tab. On **BATCH PROCESS**, click **advance options** in the **Recalculate hours On Project and tasks** row.
- In **Recalculate hour fields only for projects**, select the project in **Only for specific project**, click **Run now**, then click **Continue**.

For example, if Maria logged 12 hours on Design Review before she was removed, once you re-add her and the job finishes, her new Task Assignment shows 12 in Total Hours(Logged) (Krow__Total_Hours_Logged__c).

For other ways to recalculate hours, see [How do I recalculate hours on Project and Tasks?](https://krowsoftware.my.site.com/featurehub/article?urlName=How-do-I-recalculate-hours-on-Project-and-Tasks)

Question: I accidentally removed a resource from a task and their Task Assignment, with the hours they’d worked, was deleted. How do I get those hours back? Answer: The hours aren’t lost: the resource’s timesheet entries stay on the task, so add the resource back to the task and recalculate the project’s hours, and Klient PSA rebuilds the new Task Assignment’s logged hours from those entries. - Add the same project resource back to the task with the same role they logged time under, because Klient PSA matches time to an assignment by task, resource, and role. - Open the Klient Utilities tab. On BATCH PROCESS, click advance options in the Recalculate hours On Project and tasks row. - In Recalculate hour fields only for projects, select the project in Only for specific project, click Run now, then click Continue. For example, if Maria logged 12 hours on Design Review before she was removed, once you re-add her and the job finishes, her new Task Assignment shows 12 in Total Hours(Logged) (Krow__Total_Hours_Logged__c). For other ways to recalculate hours, see How do I recalculate hours on Project and Tasks? (https://krowsoftware.my.site.com/featurehub/article?urlName=How-do-I-recalculate-hours-on-Project-and-Tasks)
