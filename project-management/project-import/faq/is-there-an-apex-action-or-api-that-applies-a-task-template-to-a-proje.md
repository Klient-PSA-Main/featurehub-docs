---
title: "Is there an Apex action or API that applies a task template to a project with a start date for the first task, so the other task dates cascade from there?"
type: "FAQ"
feature: "Project Import"
category: "Project Management"
published: "2026-09-29"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cR8r0AE"
keywords: "CloneTemplateProjectAPI, task template start date, apex action task template, flow insert task template, cascade task dates, relative start days, task template api, reschedule tasks"
---

# Is there an Apex action or API that applies a task template to a project with a start date for the first task, so the other task dates cascade from there?

> Yes, the CloneTemplateProjectAPI Apex action inserts task templates into a project, but it has no start date parameter: the tasks are scheduled from the Project Start Date (Krow__Project_Start_Date__c) of the project you

*FAQ · [Project Import](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cR8r0AE)*

---

## Question

Is there an Apex action or API that applies a task template to a project with a start date for the first task, so the other task dates cascade from there?

## Answer

Yes, the **CloneTemplateProjectAPI** Apex action inserts task templates into a project, but it has no start date parameter: the tasks are scheduled from the **Project Start Date** (Krow__Project_Start_Date__c) of the project you insert them into.

Set the start date on the Klient Project first, then call the action with the project’s Id in **New_Project_Id** and your task template project Ids, comma-separated, in **taskTemplateProjectIds**. Each task starts its **Relative Start Days** (Krow__Relative_Start_Days__c) after the Project Start Date, counted in working days unless the project and the task include weekends, and keeps its template duration. Dependencies are copied but do not move the tasks, so open the Workspace and choose **Reschedule Tasks** in the **Actions** menu to apply them.

For example, in a project starting Monday, November 2, a 2-day task with no Relative Start Days runs November 2–3, and a 5-day task with Relative Start Days set to 5 runs November 9–13.

The action is global and invocable, so you can call it from a Flow or from Apex (Krow.CloneTemplateProjectAPI.cloneTemplateProjects). Learn more in [Clone Template Project API](https://krowsoftware.my.site.com/featurehub/article?urlName=Clone-Template-Project-API).

Question: Is there an Apex action or API that applies a task template to a project with a start date for the first task, so the other task dates cascade from there? Answer: Yes, the CloneTemplateProjectAPI Apex action inserts task templates into a project, but it has no start date parameter: the tasks are scheduled from the Project Start Date (Krow__Project_Start_Date__c) of the project you insert them into. Set the start date on the Klient Project first, then call the action with the project’s Id in New_Project_Id and your task template project Ids, comma-separated, in taskTemplateProjectIds. Each task starts its Relative Start Days (Krow__Relative_Start_Days__c) after the Project Start Date, counted in working days unless the project and the task include weekends, and keeps its template duration. Dependencies are copied but do not move the tasks, so open the Workspace and choose Reschedule Tasks in the Actions menu to apply them. For example, in a project starting Monday, November 2, a 2-day task with no Relative Start Days runs November 2–3, and a 5-day task with Relative Start Days set to 5 runs November 9–13. The action is global and invocable, so you can call it from a Flow or from Apex (Krow.CloneTemplateProjectAPI.cloneTemplateProjects). Learn more in Clone Template Project API (https://krowsoftware.my.site.com/featurehub/article?urlName=Clone-Template-Project-API).
