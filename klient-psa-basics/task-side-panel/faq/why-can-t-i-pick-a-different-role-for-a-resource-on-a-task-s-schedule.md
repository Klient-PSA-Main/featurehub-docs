---
title: "Why can’t I pick a different role for a resource on a task’s Schedule tab?"
type: "FAQ"
feature: "Task Side Panel"
category: "Klient PSA Basics"
published: "2026-10-13"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000czQf0AI"
keywords: "role dropdown only shows default role, cannot select role schedule tab, task assignment role options, change role on task, select role project workspace, add role for resource on project, multiple roles same resource, project assignment role"
---

# Why can’t I pick a different role for a resource on a task’s Schedule tab?

> The Role list on a task’s SCHEDULE tab offers only the active roles of that resource’s Project Assignments on the project, so a resource with one Project Assignment shows only that role.

*FAQ · [Task Side Panel](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000czQf0AI)*

---

## Question

Why can’t I pick a different role for a resource on a task’s Schedule tab?

## Answer

The Role list on a task’s SCHEDULE tab offers only the active roles of that resource’s Project Assignments on the project, so a resource with one Project Assignment shows only that role.

When a resource with no Project Assignment on the project is added to a task, Klient PSA creates one with the task assignment’s role, which is the resource’s default **Project Role** (Krow__Project_Role__c) unless another role was set. That is why only the default role appears.

To use another role:

- **Add a role**: create another Project Assignment for the resource on the project with that **Role** (Krow__Role__c). It then appears in the **Select Role** list on the SCHEDULE tab, and the task assignment uses that Project Assignment’s rates.
- **Replace the role**: change the Role on the existing Project Assignment. In a background job, Klient PSA moves that resource’s task assignments on the project to the new role and recalculates their rates. It also sets the new role on timesheet details linked to that assignment and their splits, including approved or invoiced time, without recalculating the rates on that time.

For example, Leo is on Portal Build as Developer. To schedule him as Architect on the design task, add a second Project Assignment for Leo with the Role Architect, then pick Architect on that task’s SCHEDULE tab.

Question: Why can’t I pick a different role for a resource on a task’s Schedule tab? Answer:

The Role list on a task’s SCHEDULE tab offers only the active roles of that resource’s Project Assignments on the project, so a resource with one Project Assignment shows only that role.

When a resource with no Project Assignment on the project is added to a task, Klient PSA creates one with the task assignment’s role, which is the resource’s default **Project Role** (Krow__Project_Role__c) unless another role was set. That is why only the default role appears.

To use another role:

- **Add a role**: create another Project Assignment for the resource on the project with that **Role** (Krow__Role__c). It then appears in the **Select Role** list on the SCHEDULE tab, and the task assignment uses that Project Assignment’s rates.
- **Replace the role**: change the Role on the existing Project Assignment. In a background job, Klient PSA moves that resource’s task assignments on the project to the new role and recalculates their rates. It also sets the new role on timesheet details linked to that assignment and their splits, including approved or invoiced time, without recalculating the rates on that time.

For example, Leo is on Portal Build as Developer. To schedule him as Architect on the design task, add a second Project Assignment for Leo with the Role Architect, then pick Architect on that task’s SCHEDULE tab.
