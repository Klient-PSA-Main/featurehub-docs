---
title: "What does the Recalculate Hours button on project do ?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIYvCAO"
keywords: "recalculate hours button, recalculate roll up fields, refresh logged hours, hours not adding up, klient utilities recalculate hours, rollup from timesheet splits, fix project hours totals, recompute hours logged, hours out of sync, total hours logged recalculation"
---

# What does the Recalculate Hours button on project do ?

> The button on project runs the same process as the Recalculate Hours utility under Klient Utilities app but for a specific project. It recalculates roll up fields on both task and project based on their related Timesheet

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIYvCAO)*

---

## Question

What does the Recalculate Hours button on project do ?

## Answer

The button on project runs the same process as the Recalculate Hours utility under Klient Utilities app but for a specific project.

It recalculates roll up fields on both task and project based on their related Timesheet Splits.

Here is the detailed answer :

The utility processes all projects that meet the following criterias:
Archived = false
Task Template = false
Project Template = false
Public Template = false

Fields used in Project Query :
Total_Hours_Logged__c
Billable_Hour_Logged__c
Billable_Amount_Logged__c
Billable_Cost_Amount_Logged__c
Total_Cost_Amount__c
Billable_Hours__c
Total_Billable_Amount__c
Non_Billable_Hours__c
Total_Non_Billable_Amount__c

Fields used in Task query:
Total_Hours_Logged__c
Total_Hours_Billable_Logged__c
Billable_Amount_Logged__c
Total_Cost_Amount__c
Billable_Hours__c
Total_Billable_Amount__c
Non_Billable_Hours__c
Total_Non_Billable_Amount__c

Fields used in Timesheet Split query :
Project_Resource__c
Project_Role__c
Hours__c
Bill_Amount__c
Cost_Amount__c
Krow_Task__c
Krow_Project__c
Billable__c
Approval_Status__c

Timesheet Splits search criteria :
Hours > 0
(CreatedDate >= : startDate AND CreatedDate < : endDate )
Limit 40000

Calculations from Timesheet Splits:

----------------
Task level
----------------

If **task **defined:
task.Total_Hours_Logged__c += split.Hours__c

if split is billable:
task.Total_Hours_Billable_Logged__c += split.Hours__c
task.Billable_Amount_Logged__c += split.Bill_Amount__c

if split is Approved:
task.Total_Cost_Amount__c += split.Cost_Amount__c

if split is billable:
task.Billable_Hours__c += split.Hours__c
task.Total_Billable_Amount__c += split.Bill_Amount__c
else
task.Non_Billable_Hours__c += split.Hours__c
task.Total_Non_Billable_Amount__c += split.Bill_Amount__c

----------------
Project level
----------------

project.Total_Hours_Logged__c += split.Hours__c

if split is billable:

project.Billable_Hour_Logged__c += split.Hours__c
project.Billable_Amount_Logged__c += split.Bill_Amount__c
project.Billable_Cost_Amount_Logged__c += split.Cost_Amount__c

if split is Approved:

project.Total_Cost_Amount__c += split.Cost_Amount__c

if split is billable:
project.Billable_Hours__c += split.Hours__c
project.Total_Billable_Amount__c += split.Bill_Amount__c
else
project.Non_Billable_Hours__c += split.Hours__c
project.Total_Non_Billable_Amount__c += split.Bill_Amount__c
