---
title: "Why can’t a project manager see a resource’s hours on other projects in the Resource Planner?"
type: "FAQ"
feature: "Resource Planner"
category: "Resource Management"
published: "2026-10-13"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000czFN0AY"
keywords: "project manager cannot see resource hours, resource looks available but is booked, resource planner missing other projects, private klient project sharing, view all klient project, sharing rule resource planner, hours hidden on other projects, klient user permission resource planner, see all resource assignments"
---

# Why can’t a project manager see a resource’s hours on other projects in the Resource Planner?

> The Resource Planner shows only assignments on projects the user can see in Salesforce, so a resource’s hours on projects that aren’t shared with that user are left out of the resource’s rows and totals.

*FAQ · [Resource Planner](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000czFN0AY)*

---

## Question

Why can’t a project manager see a resource’s hours on other projects in the Resource Planner?

## Answer

The Resource Planner shows only assignments on projects the user can see in Salesforce, so a resource’s hours on projects that aren’t shared with that user are left out of the resource’s rows and totals.

Klient Project (Krow__Project__c) is Private by default, and Project Assignments and their schedules follow the project’s sharing. A user sees a project if they own it, if record sharing gives it to them, or if they are the user on an open (not Closed) Project Assignment on it; Klient PSA then shares the project with them automatically. Because hours on other projects are missing, the resource can look available when they are not.

To let a project manager see everything a resource is booked on, an administrator can either:

- give them **View All** on Klient Project through a custom permission set (the Klient Admin permission set group includes it; Klient User does not), or
- add a sharing rule on Klient Project in **Setup > Sharing Settings** that shares the projects with those users.

For example, Lena manages Website Redesign, where Omar is booked 10 hours a week. Omar is also booked 30 hours a week on CRM Rollout, which isn’t shared with Lena, so on her planner he looks 75% free. Once a sharing rule shares all Klient Projects with Lena’s role, his row shows the full 40 hours.

If users also need to plan hours on those projects, see [Why can’t a user plan hours in the Resource Planner (“You have no project to assign.”)?](https://krowsoftware.my.site.com/customer/s/article/resource-planner-cannot-plan-hours-no-project-to-assign)

Question: Why can’t a project manager see a resource’s hours on other projects in the Resource Planner? Answer:

The Resource Planner shows only assignments on projects the user can see in Salesforce, so a resource’s hours on projects that aren’t shared with that user are left out of the resource’s rows and totals.

Klient Project (Krow__Project__c) is Private by default, and Project Assignments and their schedules follow the project’s sharing. A user sees a project if they own it, if record sharing gives it to them, or if they are the user on an open (not Closed) Project Assignment on it; Klient PSA then shares the project with them automatically. Because hours on other projects are missing, the resource can look available when they are not.

To let a project manager see everything a resource is booked on, an administrator can either:

- give them **View All** on Klient Project through a custom permission set (the Klient Admin permission set group includes it; Klient User does not), or
- add a sharing rule on Klient Project in **Setup > Sharing Settings** that shares the projects with those users.

For example, Lena manages Website Redesign, where Omar is booked 10 hours a week. Omar is also booked 30 hours a week on CRM Rollout, which isn’t shared with Lena, so on her planner he looks 75% free. Once a sharing rule shares all Klient Projects with Lena’s role, his row shows the full 40 hours.

If users also need to plan hours on those projects, see [Why can’t a user plan hours in the Resource Planner (“You have no project to assign.”)?](https://krowsoftware.my.site.com/customer/s/article/resource-planner-cannot-plan-hours-no-project-to-assign)
