---
title: "Why can’t a user plan hours in the Resource Planner (“You have no project to assign.”)?"
type: "FAQ"
feature: "Resource Planner"
category: "Resource Management"
published: "2026-10-13"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000czVV0AY"
keywords: "you have no project to assign, cannot plan hours resource planner, new user cannot add hours, add project to resource planner, resource planner plus icon no projects, private project edit access planner, modify all klient project, sharing rule read write klient project, resource planner read only"
---

# Why can’t a user plan hours in the Resource Planner (“You have no project to assign.”)?

> When you click the + icon on a resource’s row to add a project, the Resource Planner lists only projects you can edit, and shows “You have no project to assign.” when there are none.

*FAQ · [Resource Planner](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000czVV0AY)*

---

## Question

Why can’t a user plan hours in the Resource Planner (“You have no project to assign.”)?

## Answer

When you click the + icon on a resource’s row to add a project, the Resource Planner lists only projects you can edit, and shows “You have no project to assign.” when there are none.

The list also leaves out templates and archived projects. Klient Project (Krow__Project__c) is Private by default, so a user can edit a project only if they own it, have Modify All on Klient Project, have Edit access through sharing, or are the user on an open Project Assignment on it (Klient PSA then gives them Edit access automatically). The + icon appears only for users who can create Project Assignments.

To let a user plan on more projects, an administrator can:

- add the user to the projects with a Project Assignment;
- give them **Modify All** on Klient Project through a custom permission set (the Klient Admin permission set group includes it; Klient User does not); or
- add a sharing rule on Klient Project with Read/Write access.

Also check that the planner isn’t read-only for the user, which removes adding projects: **Enable Read Only Mode Resource Planner** (Krow__Enable_Read_Only_Mode_Resource_Planner__c) in Klient User Configuration, or on My Schedule, the Klient User Read Only permission set group or **Enable Editable My Schedule** unchecked in Klient Configuration. Users also need Create and Edit access to the Project Assignment Schedule fields to save hours.

For example, new project managers Eva and Marc see “You have no project to assign.” because they don’t own any project and aren’t assigned to one. After an administrator adds a Read/Write sharing rule on Klient Project for their role, the list shows the projects.

If they can’t see a resource’s hours on other projects, see [Why can’t a project manager see a resource’s hours on other projects in the Resource Planner?](https://krowsoftware.my.site.com/customer/s/article/resource-planner-pm-cannot-see-hours-other-projects)

Question: Why can’t a user plan hours in the Resource Planner (“You have no project to assign.”)? Answer:

When you click the + icon on a resource’s row to add a project, the Resource Planner lists only projects you can edit, and shows “You have no project to assign.” when there are none.

The list also leaves out templates and archived projects. Klient Project (Krow__Project__c) is Private by default, so a user can edit a project only if they own it, have Modify All on Klient Project, have Edit access through sharing, or are the user on an open Project Assignment on it (Klient PSA then gives them Edit access automatically). The + icon appears only for users who can create Project Assignments.

To let a user plan on more projects, an administrator can:

- add the user to the projects with a Project Assignment;
- give them **Modify All** on Klient Project through a custom permission set (the Klient Admin permission set group includes it; Klient User does not); or
- add a sharing rule on Klient Project with Read/Write access.

Also check that the planner isn’t read-only for the user, which removes adding projects: **Enable Read Only Mode Resource Planner** (Krow__Enable_Read_Only_Mode_Resource_Planner__c) in Klient User Configuration, or on My Schedule, the Klient User Read Only permission set group or **Enable Editable My Schedule** unchecked in Klient Configuration. Users also need Create and Edit access to the Project Assignment Schedule fields to save hours.

For example, new project managers Eva and Marc see “You have no project to assign.” because they don’t own any project and aren’t assigned to one. After an administrator adds a Read/Write sharing rule on Klient Project for their role, the list shows the projects.

If they can’t see a resource’s hours on other projects, see [Why can’t a project manager see a resource’s hours on other projects in the Resource Planner?](https://krowsoftware.my.site.com/customer/s/article/resource-planner-pm-cannot-see-hours-other-projects)
