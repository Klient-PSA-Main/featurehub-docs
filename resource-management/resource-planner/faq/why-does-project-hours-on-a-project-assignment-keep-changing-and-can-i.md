---
title: "Why does Project Hours on a Project Assignment keep changing, and can I stop it?"
type: "FAQ"
feature: "Resource Planner"
category: "Resource Management"
published: "2026-10-13"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000czGz0AI"
keywords: "project hours keep changing, project hours dropped to 0, project hours recalculated from schedules, deleted schedule changed project hours, keep sold hours on project assignment, stop project hours update, sync project task schedules project hours, project assignment start date end date changed, original hours lost"
---

# Why does Project Hours on a Project Assignment keep changing, and can I stop it?

> Project Hours on a Project Assignment is always recalculated from its Project Assignment Schedules, and no setting turns this off.

*FAQ · [Resource Planner](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000czGz0AI)*

---

## Question

Why does Project Hours on a Project Assignment keep changing, and can I stop it?

## Answer

Project Hours on a Project Assignment is always recalculated from its Project Assignment Schedules, and no setting turns this off.

Whenever one of the assignment’s schedules is created, changed or deleted, wherever the change is made, Klient PSA sets **Project Hours** (Krow__Project_Hours__c) to the total of the schedules’ weekly hours, and resets the assignment’s **Start Date** and **End Date** to the earliest and latest schedule dates. If every schedule is deleted, Project Hours becomes 0 and the dates fall back to the project’s dates. The update runs in the background, so the new value can take a moment to appear.

Neither **Sync Project/Task Schedules** (Krow__Sync_Project_Task_Schedules__c) nor **Schedule Resource** (Krow__Schedule_Resource__c) on the project stops this. With Schedule Resource checked, editing Project Hours on the record deletes and rebuilds the schedules, spreading the new hours from the Start Date at the assignment’s daily hours, and Project Hours is then recalculated from those schedules.

For example, Priya’s 500-hour assignment is scheduled at 50 hours a week. When one week’s schedule is deleted on the Resource Planner, Project Hours drops to 450.

To keep the hours you originally sold, store them in a separate custom field on Project Assignment, for example Sold Hours, and report on it next to Project Hours. A built-in fixed sold-hours field is not available; to ask for it, post or vote on the idea in the [Idea Exchange](https://krowsoftware.my.site.com/featurehub/idea-exchange).

Question: Why does Project Hours on a Project Assignment keep changing, and can I stop it? Answer:

Project Hours on a Project Assignment is always recalculated from its Project Assignment Schedules, and no setting turns this off.

Whenever one of the assignment’s schedules is created, changed or deleted, wherever the change is made, Klient PSA sets **Project Hours** (Krow__Project_Hours__c) to the total of the schedules’ weekly hours, and resets the assignment’s **Start Date** and **End Date** to the earliest and latest schedule dates. If every schedule is deleted, Project Hours becomes 0 and the dates fall back to the project’s dates. The update runs in the background, so the new value can take a moment to appear.

Neither **Sync Project/Task Schedules** (Krow__Sync_Project_Task_Schedules__c) nor **Schedule Resource** (Krow__Schedule_Resource__c) on the project stops this. With Schedule Resource checked, editing Project Hours on the record deletes and rebuilds the schedules, spreading the new hours from the Start Date at the assignment’s daily hours, and Project Hours is then recalculated from those schedules.

For example, Priya’s 500-hour assignment is scheduled at 50 hours a week. When one week’s schedule is deleted on the Resource Planner, Project Hours drops to 450.

To keep the hours you originally sold, store them in a separate custom field on Project Assignment, for example Sold Hours, and report on it next to Project Hours. A built-in fixed sold-hours field is not available; to ask for it, post or vote on the idea in the [Idea Exchange](https://krowsoftware.my.site.com/featurehub/idea-exchange).
