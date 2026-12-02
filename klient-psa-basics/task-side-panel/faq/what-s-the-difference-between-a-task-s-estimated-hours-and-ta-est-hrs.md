---
title: "What’s the difference between a task’s Estimated Hours and TA Est. Hrs, and which one does forecasting use?"
type: "FAQ"
feature: "Task Side Panel"
category: "Klient PSA Basics"
published: "2026-10-01"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cVPN0A2"
keywords: "task estimated hours vs ta est hrs, ta est. hrs, task assignment estimated hours, assignment estimated hours, estimated hours vs scheduled hours, which hours does project forecast use, project forecast hours, forecast hours source, estimated cost task assignment, use project planned hour for forecasting"
---

# What’s the difference between a task’s Estimated Hours and TA Est. Hrs, and which one does forecasting use?

> A task’s Estimated Hours is the total effort for the whole task and drives its scheduling, while TA Est. Hrs is an optional estimate for one resource’s assignment that only feeds that assignment’s Estimated Cost and Esti

*FAQ · [Task Side Panel](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cVPN0A2)*

---

## Question

What’s the difference between a task’s Estimated Hours and TA Est. Hrs, and which one does forecasting use?

## Answer

A task’s Estimated Hours is the total effort for the whole task and drives its scheduling, while TA Est. Hrs is an optional estimate for one resource’s assignment that only feeds that assignment’s Estimated Cost and Estimated Revenue. Project Forecast uses neither: it forecasts from the hours that are actually scheduled.

- **Estimated Hours** (Krow__Estimated_Hours__c on Krow__Task__c) is the hours you expect the task to take. When you assign resources, Klient PSA fills each assignment’s **Hours** (Krow__Hour__c) from it, so it becomes the scheduled hours. How it is split depends on the task’s Scheduling Mode, and on Manual tasks nothing is filled in. The task’s **Variance** shows Estimated Hours minus Scheduled Hours.
- **TA Est. Hrs** is the Estimated Hours (Krow__Estimated_Hours__c on Krow__Task_Assignment__c) of one assignment, shown as a column on the task’s **SCHEDULE** tab. You type it there. It is never filled in or split from the task, and it creates or changes no schedule. It sets the assignment’s **Estimated Cost** (TA Est. Hrs × cost rate) and **Estimated Revenue** (TA Est. Hrs × bill rate), so you can compare a per-resource budget with what is scheduled.
- **Hours**, in the next column, is what is scheduled for that resource. It adds up to the task’s **Scheduled Hours**.

Project Forecast (the **Run Project Forecast** button, the **Run Forecasting** tab or the scheduled forecast job) takes its Forecast Hours from the task assignment schedules, the hours behind the **Hours** column. If **Use Project Planned Hour for Forecasting** (Krow__Use_Project_Planned_Hour_for_Forecasting__c) is checked in the Klient Configuration custom setting, it uses the project assignment schedules from the Resource Planner instead. Neither Estimated Hours nor TA Est. Hrs feeds the forecast; each forecast record only shows the project’s Estimated Hours for reference.

For example, a task has 40 Estimated Hours, and a consultant is scheduled for 30 Hours with 35 in TA Est. Hrs. The forecast counts 30 hours, the assignment’s Estimated Cost uses 35 hours, and the task’s Variance shows 10 hours still to schedule.

Question: What’s the difference between a task’s Estimated Hours and TA Est. Hrs, and which one does forecasting use? Answer: A task’s Estimated Hours is the total effort for the whole task and drives its scheduling, while TA Est. Hrs is an optional estimate for one resource’s assignment that only feeds that assignment’s Estimated Cost and Estimated Revenue. Project Forecast uses neither: it forecasts from the hours that are actually scheduled. - Estimated Hours (Krow__Estimated_Hours__c on Krow__Task__c) is the hours you expect the task to take. When you assign resources, Klient PSA fills each assignment’s Hours (Krow__Hour__c) from it, so it becomes the scheduled hours. How it is split depends on the task’s Scheduling Mode, and on Manual tasks nothing is filled in. The task’s Variance shows Estimated Hours minus Scheduled Hours. - TA Est. Hrs is the Estimated Hours (Krow__Estimated_Hours__c on Krow__Task_Assignment__c) of one assignment, shown as a column on the task’s SCHEDULE tab. You type it there. It is never filled in or split from the task, and it creates or changes no schedule. It sets the assignment’s Estimated Cost (TA Est. Hrs × cost rate) and Estimated Revenue (TA Est. Hrs × bill rate), so you can compare a per-resource budget with what is scheduled. - Hours, in the next column, is what is scheduled for that resource. It adds up to the task’s Scheduled Hours. Project Forecast (the Run Project Forecast button, the Run Forecasting tab or the scheduled forecast job) takes its Forecast Hours from the task assignment schedules, the hours behind the Hours column. If Use Project Planned Hour for Forecasting (Krow__Use_Project_Planned_Hour_for_Forecasting__c) is checked in the Klient Configuration custom setting, it uses the project assignment schedules from the Resource Planner instead. Neither Estimated Hours nor TA Est. Hrs feeds the forecast; each forecast record only shows the project’s Estimated Hours for reference. For example, a task has 40 Estimated Hours, and a consultant is scheduled for 30 Hours with 35 in TA Est. Hrs. The forecast counts 30 hours, the assignment’s Estimated Cost uses 35 hours, and the task’s Variance shows 10 hours still to schedule.
