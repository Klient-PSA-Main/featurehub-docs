---
title: "Why do two users see different hours or percentages on the Resource Planner?"
type: "FAQ"
feature: "Resource Planner"
category: "Resource Management"
published: "2026-10-13"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000czKD0AY"
keywords: "resource planner different numbers for different users, scheduled percentage differs between users, two users see different hours, display billable tasks only on planners, klient user configuration planner, billable only toggle, non-billable tasks missing from planner, planner totals don’t match colleague"
---

# Why do two users see different hours or percentages on the Resource Planner?

> Usually one of the users has Display Billable Tasks Only On Planners checked, so their Scheduled view leaves out hours on tasks that are not Billable.

*FAQ · [Resource Planner](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000czKD0AY)*

---

## Question

Why do two users see different hours or percentages on the Resource Planner?

## Answer

Usually one of the users has Display Billable Tasks Only On Planners checked, so their Scheduled view leaves out hours on tasks that are not Billable.

**Display Billable Tasks Only On Planners** (Krow__Display_Billable_Tasks_Only_On_Planners__c) is in the **Klient User Configuration** (Krow__Krow_User_Configuration__c) custom setting. It affects only the Scheduled view. Klient PSA reads the user’s own record if there is one, otherwise the record for their profile, otherwise the org-wide default. A user or profile record replaces the org default for every field, so changing the org default doesn’t change users who have their own record.

To compare, go to **Setup > Custom Settings > Klient User Configuration > Manage**, check the default and any rows for the two users or their profiles, and align the setting.

Also compare the planner settings each user has on: **Billable Project Only** (the **Billable Only** button in the toolbar; assignments on billable projects only), **Hide Completed Projects**, **Hide Completed Tasks**, **Hide Placeholders** and **Hide Empty Rows**. Users also see only projects shared with them; see [Why can’t a project manager see a resource’s hours on other projects in the Resource Planner?](https://krowsoftware.my.site.com/customer/s/article/resource-planner-pm-cannot-see-hours-other-projects)

When a task is added in the project workspace on a billable project, its **Billable** (Krow__Billable__c) box is checked. Changing the project’s Billable later doesn’t update existing tasks, so check Billable on the tasks themselves.

For example, Theo works 40 hours a week. Nina sees him at 90% for the week and Theo sees himself at 60%. Theo has his own Klient User Configuration record with the setting checked, so his view leaves out 12 hours on non-billable internal tasks.

Question: Why do two users see different hours or percentages on the Resource Planner? Answer:

Usually one of the users has Display Billable Tasks Only On Planners checked, so their Scheduled view leaves out hours on tasks that are not Billable.

**Display Billable Tasks Only On Planners** (Krow__Display_Billable_Tasks_Only_On_Planners__c) is in the **Klient User Configuration** (Krow__Krow_User_Configuration__c) custom setting. It affects only the Scheduled view. Klient PSA reads the user’s own record if there is one, otherwise the record for their profile, otherwise the org-wide default. A user or profile record replaces the org default for every field, so changing the org default doesn’t change users who have their own record.

To compare, go to **Setup > Custom Settings > Klient User Configuration > Manage**, check the default and any rows for the two users or their profiles, and align the setting.

Also compare the planner settings each user has on: **Billable Project Only** (the **Billable Only** button in the toolbar; assignments on billable projects only), **Hide Completed Projects**, **Hide Completed Tasks**, **Hide Placeholders** and **Hide Empty Rows**. Users also see only projects shared with them; see [Why can’t a project manager see a resource’s hours on other projects in the Resource Planner?](https://krowsoftware.my.site.com/customer/s/article/resource-planner-pm-cannot-see-hours-other-projects)

When a task is added in the project workspace on a billable project, its **Billable** (Krow__Billable__c) box is checked. Changing the project’s Billable later doesn’t update existing tasks, so check Billable on the tasks themselves.

For example, Theo works 40 hours a week. Nina sees him at 90% for the week and Theo sees himself at 60%. Theo has his own Klient User Configuration record with the setting checked, so his view leaves out 12 hours on non-billable internal tasks.
