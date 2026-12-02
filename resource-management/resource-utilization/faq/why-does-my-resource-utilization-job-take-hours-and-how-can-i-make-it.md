---
title: "Why does my Resource Utilization job take hours, and how can I make it faster?"
type: "FAQ"
feature: "Resource Utilization"
category: "Resource Management"
published: "2026-10-09"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cpnt0AA"
keywords: "resource utilization slow, utilization job takes hours, ResourceUtilizationScheduler, ResourceUtilizationSchedulerFull, batch size, exclude from utilization, long running utilization job"
---

# Why does my Resource Utilization job take hours, and how can I make it faster?

> The Resource Utilization jobs process one Project Resource at a time, so their run time grows with the number of resources and no batch size setting changes it.

*FAQ · [Resource Utilization](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cpnt0AA)*

---

## Question

Why does my Resource Utilization job take hours, and how can I make it faster?

## Answer

The Resource Utilization jobs process one Project Resource at a time, so their run time grows with the number of resources and no batch size setting changes it. Every Project Resource that is not marked Exclude from Utilization is calculated, including inactive ones, and when both Create Resource Utilization by Month and Create Resource Utilization by Week are checked in Klient Configuration, each resource is calculated twice. To shorten the job: - Check Exclude from Utilization (Krow__Exclude_from_Utilization__c) on Project Resources who don’t need utilization, such as former employees, contractors or placeholders. - Uncheck Include in Utilization (Krow__Include_in_Utilization__c) on projects that shouldn’t count. - Keep only one of Create Resource Utilization by Month or by Week checked. - Run the Full job (Krow__ResourceUtilizationSchedulerFull) monthly or on demand, not weekly. It deletes and rebuilds every resource’s full history. Changing PA Utilization Process Batch Size or checking Disable Resource Utilization in Klient Trigger Settings does not change how long these jobs take. For example, if 250 of your 600 Project Resources are former employees, excluding them leaves 350 resources for the job to process. If the job is still too slow, contact Klient Support with your number of Project Resources and the job’s run time from Setup > Apex Jobs.

Question: Why does my Resource Utilization job take hours, and how can I make it faster? Answer: The Resource Utilization jobs process one Project Resource at a time, so their run time grows with the number of resources and no batch size setting changes it. Every Project Resource that is not marked Exclude from Utilization is calculated, including inactive ones, and when both Create Resource Utilization by Month and Create Resource Utilization by Week are checked in Klient Configuration, each resource is calculated twice. To shorten the job: - Check Exclude from Utilization (Krow__Exclude_from_Utilization__c) on Project Resources who don’t need utilization, such as former employees, contractors or placeholders. - Uncheck Include in Utilization (Krow__Include_in_Utilization__c) on projects that shouldn’t count. - Keep only one of Create Resource Utilization by Month or by Week checked. - Run the Full job (Krow__ResourceUtilizationSchedulerFull) monthly or on demand, not weekly. It deletes and rebuilds every resource’s full history. Changing PA Utilization Process Batch Size or checking Disable Resource Utilization in Klient Trigger Settings does not change how long these jobs take. For example, if 250 of your 600 Project Resources are former employees, excluding them leaves 350 resources for the job to process. If the job is still too slow, contact Klient Support with your number of Project Resources and the job’s run time from Setup > Apex Jobs.
